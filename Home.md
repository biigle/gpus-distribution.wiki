This is an example setup of a machine that should run BIIGLE. It is based on a clean install of Ubuntu 18.04 with the user `ubuntu` and an NVIDIA GPU.

1. Run `sudo apt update && sudo apt upgrade`.

3. Install the GPU drivers:
   ```bash
   sudo apt install --no-install-recommends nvidia-driver-390 nvidia-cuda-toolkit
   ```

4. Reboot the machine to activate the driver.

5. Add the [Docker PPA](https://docs.docker.com/install/linux/docker-ce/ubuntu/#set-up-the-repository) but don't install Docker yet:
   ```bash
   sudo apt-get -y install apt-transport-https ca-certificates curl software-properties-common
   curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -
   echo "deb [arch=amd64] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list
   ```

6. Install [nvidia-docker2](https://github.com/NVIDIA/nvidia-docker#ubuntu-140416041804-debian-jessiestretch) (this installs the appropriate Docker version, too):
   ```bash
   curl -s -L https://nvidia.github.io/nvidia-docker/gpgkey | sudo apt-key add -
   distribution=$(. /etc/os-release;echo $ID$VERSION_ID)
   curl -s -L https://nvidia.github.io/nvidia-docker/$distribution/nvidia-docker.list | sudo tee /etc/apt/sources.list.d/nvidia-docker.list
   sudo apt-get update
   sudo apt-get install -y --no-install-recommends nvidia-docker2
   sudo pkill -SIGHUP dockerd
   ```
7. Run `sudo usermod -a -G docker ubuntu` to add the ubuntu user to the docker group.

8. [Install Docker Compose](https://docs.docker.com/compose/install/#install-as-a-container) as a Docker container.

9. Upload this repository to the location where the GPU server should run (e.g. `/mnt` or `/var/biigle-gpus`).

10. Follow the [installation instructions](https://github.com/biigle/gpus-distribution#installation).
