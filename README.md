# AI Robot Desktop

AI Robot Desktop enables users to run ROS 2 simulations inside a Docker container via a VNC desktop.

[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue)](LICENSE)
[![ROS 2](https://img.shields.io/badge/ROS_2-Foxy-blue?logo=ros&logoColor=white)](https://docs.ros.org/en/foxy/)
[![Ubuntu](https://img.shields.io/badge/Ubuntu-20.04-blue?logo=ubuntu&logoColor=white)](https://releases.ubuntu.com/focal/)
[![Docker](https://img.shields.io/badge/Docker-Image-blue?logo=docker&logoColor=white)](https://www.docker.com/)

This repository was forked from [AI-Robot-Book/docker-ros2-desktop-ai-robot-book](https://github.com/AI-Robot-Book/docker-ros2-desktop-ai-robot-book), which provides a containerized environment and teaching materials for the book *｢ROS2とPythonで作って学ぶAIロボット入門｣* (also known as *"AI Robot Book"*) published by Kodansha and written by Kosei Demura, Yoshinobu Hagiwara, Yasuhiro Masutani, and Jeffrey Too Chuan Tan.
This fork, renamed `ai-robot-desktop`, includes minor corrections and enhancements made by [Coarobo GK](https://coarobo.com/) for deploying the original materials in a cloud environment.

> [!NOTE]
> This project is privately hosted on GitLab at [coarobo/panasonic/ai-robot-desktop](https://gitlab.com/coarobo/panasonic/ai-robot-desktop) for development and publicly mirrored on GitHub at [coarobo/ai-robot-desktop](https://github.com/coarobo/ai-robot-desktop) for usage.
> Only developers with write access to the repository on GitLab can push new code or images.

## 📚 Original Work

> [!NOTE]
> The links below point to the files of [AI-Robot-Book/docker-ros2-desktop-ai-robot-book](https://github.com/AI-Robot-Book/docker-ros2-desktop-ai-robot-book) at the time of forking, at commit [`ed9bbe1420`](https://github.com/AI-Robot-Book/docker-ros2-desktop-ai-robot-book/tree/ed9bbe1420c790f4934ea0d9bb0918cd969d907f).
> [`NOTICE`](NOTICE) names the two projects that this repository descends from.

**Original license:**
- `LICENSE`: [AI-Robot-Book/docker-ros2-desktop-ai-robot-book/LICENSE](https://github.com/AI-Robot-Book/docker-ros2-desktop-ai-robot-book/blob/ed9bbe1420c790f4934ea0d9bb0918cd969d907f/LICENSE)

**Original documentation:**
- `README.md`: [AI-Robot-Book/docker-ros2-desktop-ai-robot-book/README.md](https://github.com/AI-Robot-Book/docker-ros2-desktop-ai-robot-book/blob/ed9bbe1420c790f4934ea0d9bb0918cd969d907f/README.md)
- `README-original.md`: [AI-Robot-Book/docker-ros2-desktop-ai-robot-book/README-original.md](https://github.com/AI-Robot-Book/docker-ros2-desktop-ai-robot-book/blob/ed9bbe1420c790f4934ea0d9bb0918cd969d907f/README-original.md)
- `ARCHITECTURE.md`: [AI-Robot-Book/docker-ros2-desktop-ai-robot-book/ARCHITECTURE.md](https://github.com/AI-Robot-Book/docker-ros2-desktop-ai-robot-book/blob/ed9bbe1420c790f4934ea0d9bb0918cd969d907f/ARCHITECTURE.md)
- `DEVELOPMENT.md`: [AI-Robot-Book/docker-ros2-desktop-ai-robot-book/DEVELOPMENT.md](https://github.com/AI-Robot-Book/docker-ros2-desktop-ai-robot-book/blob/ed9bbe1420c790f4934ea0d9bb0918cd969d907f/DEVELOPMENT.md)

## 📦 Installation Steps

1. Clone the Git repository:
   1. If you are a user, clone the Git repository from GitHub (public access):
      ```bash
      git clone --recursive https://github.com/coarobo/ai-robot-desktop.git
      ```
   2. If you are a developer, clone the Git repository from GitLab (private access):
      ```bash
      git clone --recursive https://gitlab.com/coarobo/panasonic/ai-robot-desktop.git
      ```
2. Pull the `latest` image from the Docker registry on GitLab (public access):
   ```bash
   docker login -u "gitlab+deploy-token-1977716" -p "SCh-JaCU2cdHoaQ6_YHY" registry.gitlab.com/coarobo/panasonic/ai-robot-desktop
   docker pull registry.gitlab.com/coarobo/panasonic/ai-robot-desktop/ai-robot-image:latest
   ```
3. Run the Docker container:
   ```bash
   cd ai-robot-desktop/
   ./run.bash
   ```
4. Connect to the VNC desktop: [http://localhost:6080](http://localhost:6080)

Two other scripts run the same image, and each script opens its own ports:

| Script         | Host    | Web browser             | VNC viewer        | Remote Desktop client |
| -------------- | ------- | ----------------------- | ----------------- | --------------------- |
| `run.bash`     | Linux   | `http://localhost:6080` | `localhost:15900` | None                  |
| `rdp-run.bash` | Linux   | None                    | None              | `localhost:13389`     |
| `run.bat`      | Windows | `http://localhost:6080` | `localhost:15900` | `localhost:13389`     |

## 🏗️ Image Build

> [!NOTE]
> The image was last built and tested on Ubuntu 20.04 LTS on 2023-04-23.

> [!WARNING]
> Build the image with `build.bash` and never with `make`.
> The `Makefile` predates the ROS 2 image, and its targets can delete `Dockerfile` or generate it again from `Dockerfile.j2`, which holds no ROS 2.

1. Clone the Git repository, as in the first step of the [Installation Steps](#-installation-steps).
2. Build the Docker image:
   ```bash
   cd ai-robot-desktop/
   ./build.bash
   ```
3. Push a newer `latest` image to the Docker registry on GitLab (private access):
   ```bash
   docker login registry.gitlab.com/coarobo/panasonic/ai-robot-desktop
   docker push registry.gitlab.com/coarobo/panasonic/ai-robot-desktop/ai-robot-image:latest
   ```

## ⚖️ Software License

This project is licensed under the Apache License 2.0, whose full text is in [`LICENSE`](LICENSE).
