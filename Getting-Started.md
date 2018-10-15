## Prerequisites

[Docker](https://docs.docker.com/install/) and [docker-compose](https://docs.docker.com/compose/install/)
is required. You can follow their documentation for installation in the links provided.

 - [Windows 10 Home Toolbox Download](https://docs.docker.com/toolbox/toolbox_install_windows/)
 - [Ubuntu Installation](https://docs.docker.com/install/linux/docker-ce/ubuntu/)

> If you do not want to us docker you can install the python dependencies using the `requirments.txt` and then run the Flask server. You also most setup a MongoDB database and point the Flask server to it, in order for the annotator to work.

## Installing with Docker

Create a copy of this repository:
```bash
git clone https://github.com/jsbroks/coco-annotator
cd coco-annotator
```
Run the application using docker compose:
```bash
docker-compose up --build
```

Give it a few minutes to build the docker image.

Now, you can now access the website (<http://localhost:5000/>).

### Windows
Due to limitations of CIFS implementation in Linux kernel, file change events in mounted folders of a host are not propagated to a container by Docker for Windows ([source](https://forums.docker.com/t/file-system-watch-does-not-work-with-mounted-volumes/12038)). You can install [docker-windows-volume-watcher](https://pypi.org/project/docker-windows-volume-watcher/) or move the images into the datasets directory to fix this issue.

### MacOS
Installation has not been tested.

## End-to-end Examples
 - [Creating a basic shapes dataset](https://github.com/jsbroks/coco-annotator/wiki/Creating-a-Basic-Shape-Dataset)