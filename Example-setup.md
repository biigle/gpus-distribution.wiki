# Setup of BIIGLE with GPU computing resources

Some BIIGLE modules, such as [`biigle/maia`](https://github.com/biigle/maia), may require GPU computing resources. This wiki describes how to set up a BIIGLE instance with access to GPU computing resources by setting up a working instance with the `biigle/maia` module.

## Prerequisites

This wiki assumes that you already have a working BIIGLE instance. Head over to [`biigle\distribution`](https://github.com/biigle/distribution) to get started if you don't have a running instance.

In addition, you need the NVIDIA GPU drivers, Docker, nvidia-docker2 and Docker Compose installed on the GPU machine(s) that should perform GPU computing. You can find example installation instructions [here](https://github.com/biigle/gpus-distribution/wiki/Example-installation).

## Basic Concepts

BIIGLE can be flexibly configured to use GPU computing resources in various scenarios. The GPU can be located on the same machine on which the BIIGLE instance is running ([Same Host GPU](#same-host-gpu)), the GPU can be located on another machine ([Single Remote Host GPU](#single-remote-host-gpu)) or many GPUs can be located on many remote machines ([Many Remote Host GPUs](#many-remote-host-gpus)).

To enable the flexible configuration, BIIGLE makes extensive use of [job queues](https://laravel.com/docs/6.x/queues). Jobs that should be executed on a GPU are submitted to a special "GPU" queue. Once a job is finished, the results are submitted back to a special "GPU Response" queue. Read on for a detailed description of the setup for the different scenarios:

- [Same Host GPU](#same-host-gpu)

- [Single Remote Host GPU](#single-remote-host-gpu)

- [Many Remote Host GPUs](#many-remote-host-gpus)

## Same Host GPU

This is the simplest setup. In this scenario, the GPU is available on the same host that runs the BIIGLE instance. However, BIIGLE still makes use of special queues for GPU jobs and responses to distinguish between regular jobs and those that should be executed on a GPU. This requires a dedicated queue worker for GPU jobs. Follow these steps for the setup:

### 1. Install `biigle/maia`

To install the `biigle/maia` in your BIIGLE instance, take a look at the [installation instructions](https://github.com/biigle/maia#installation). Since we are working with a BIIGLE production configuration based on [`biigle\distribution`](https://github.com/biigle/distribution) the installation works as follows:

1. Add `biigle/maia` to the [list of Composer requirements](https://github.com/biigle/distribution/blob/5a7f58e1d9e1778b3ad753d19bc7f9f86a53c4b0/build/build.dockerfile#L42) in `build.dockerfile`.

2. Append the following line to the [modification command](https://github.com/biigle/distribution/blob/5a7f58e1d9e1778b3ad753d19bc7f9f86a53c4b0/build/build.dockerfile#L56) for the service providers array:

   ```
   && sed -i '/Insert Biigle module service providers/i Biigle\\Modules\\Maia\\MaiaServiceProvider::class,' config/app.php
   ```

3. Configure the [storage disks (step 4)](https://github.com/biigle/maia#in-your-biigle-application-instance) required by `biigle/maia` in [`filesystems.php`](https://github.com/biigle/distribution/blob/master/build/config/filesystems.php).

### 2. Configure `biigle/maia`

By default `biigle/maia` submits jobs that should be executed on a GPU to the `default` queue of the `gpu` connection. In this scenario, no extra `gpu` connection is required. Instead, the regular `redis` connection can be used. To distinguish the jobs, we use a new `gpu` queue for this connection. To implement the configuration, add this to the `build/.env` file:

```
MAIA_REQUEST_QUEUE=gpu
MAIA_REQUEST_CONNECTION=redis
```

Similarly by default, `biigle/maia` submits GPU results to the `default` queue of the `gpu-response` connection. Here, we can use the `default` queue of the `redis` connection. Again, append this to `build/.env`:

```
MAIA_RESPONSE_QUEUE=default
MAIA_RESPONSE_CONNECTION=redis
```

Finally, `biigle/maia` has some configuration options that can be adjusted to the computing capabilities of the machine and GPU. `MAIA_AVAILABLE_BYTES` can be set to the available memory of the GPU. As a rule of thumb, you should set this option to 1 GB less than the actual size of the GPU memory, as it can't be used in its entirety. `MAIA_MAX_WORKERS` can be set to the number of CPU cores that MAIA is allowed to use during processing. As BIIGLE runs on the same machine, you should spare some cores for this. An example configuration for a machine with 16 GB GPU memory and 14 CPU cores looks like this:

```
MAIA_AVAILABLE_BYTES=15E+9
MAIA_MAX_WORKERS=10
```

### 3. Add a GPU Queue Worker

Now we have to add a new queue worker to your production setup, which is actually able to process jobs on the GPU. Create the file `build/gpu-worker.dockerfile` with the following content:

```dockerfile
FROM biigle/build-dist AS intermediate

FROM docker.pkg.github.com/biigle/gpus/gpus-worker

COPY --from=intermediate /etc/localtime /etc/localtime
COPY --from=intermediate /etc/timezone /etc/timezone
COPY --from=intermediate /var/www /var/www
```

Then add the following line to [`build/build.sh`](https://github.com/biigle/distribution/blob/5a7f58e1d9e1778b3ad753d19bc7f9f86a53c4b0/build/build.sh#L36):

```sh
docker build -f gpu-worker.dockerfile -t biigle/gpu-worker-dist:$VERSION .
```

Finally, add the new queue worker service to the file [`docker-compose.yml`](https://github.com/biigle/distribution/blob/master/docker-compose.yaml):

```yaml
gpu-worker:
   image: biigle/gpu-worker-dist
   user: ${USER_ID}:${GROUP_ID}
   runtime: nvidia
   restart: always
   depends_on:
      - cache
   volumes_from:
      - app
   init: true
   command: "php -d memory_limit=1G artisan queue:work --queue=gpu --sleep=5 --tries=1 --timeout=0"
```

This service will start a Docker container with access to the GPU which processes all jobs that are submitted to the new `gpu` queue.

### 4. Finish the Installation

To finish the setup, perform these steps:

- Run `build/build.sh` to build the Docker image for the new GPU worker.

- Run `./artisan migrate` to apply the database migration of `biigle/maia`.

- Run `docker-compose up -d` to update the running services and start the GPU worker service.

## Single Remote Host GPU

todo

## Many Remote Host GPUs

todo
