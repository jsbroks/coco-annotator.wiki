## Prerequisites

[Docker](https://docs.docker.com/install/) and [docker-compose](https://docs.docker.com/compose/install/)
is required. You can follow their documentation for installation in the links provided.

## Installing

Create a copy of this repository:
```bash
git clone https://github.com/jsbroks/coco-annotator
cd coco-annotator
```

**Windows users, please read the following [section](https://github.com/jsbroks/coco-annotator/wiki/Getting-Started#windows-users) before continuing.**

Run the application using docker compose:
```bash
docker-compose up --build
```

Give it a few minutes to build the docker image.

Now, you can now access the website (<http://localhost:5000/>).

### Windows Users
Windows docker containers are not compatible with the memory mapped files used by MongoDB. This means it is not possible to run MongoDB container with the data directory mapped to the host ([source](https://github.com/docker-library/docs/blob/b78d49c9dffe5dd8b3ffd1db338c62b9e1fc3db8/mongo/content.md#where-to-store-data), [issue](https://github.com/jsbroks/coco-annotator/issues/30)).

In order to fix this issue you can remove
```YAML
        volumes:
            - './data/db:/data/db'
```
from the `docker-compose.yml`.

### MacOS
Not tested.

## End-to-end Examples
 - [Creating a basic shapes dataset](https://github.com/jsbroks/coco-annotator/wiki/Creating-a-Basic-Shape-Dataset)