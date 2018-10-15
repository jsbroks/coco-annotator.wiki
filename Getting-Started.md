## Prerequisites

[Docker](https://docs.docker.com/install/) and [docker-compose](https://docs.docker.com/compose/install/)
is required. You can follow their documentation for installation in the links provided.

## Installing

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

### MacOS
Not tested.

## End-to-end Examples
 - [Creating a basic shapes dataset](https://github.com/jsbroks/coco-annotator/wiki/Creating-a-Basic-Shape-Dataset)