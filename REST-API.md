The COCO Annotator API is organized around [REST](https://en.wikipedia.org/wiki/Representational_state_transfer). The API has predictable, resource-oriented URLs, and uses HTTP response codes to indicate API errors. JSON is returned by most API responses and will be stated otherwise if not.

A swagger interface can be found at `localhost:5000/api` which lists each endpoint and allows you to call it from your web browser.

## Contents
  - [Image](https://github.com/jsbroks/coco-annotator/wiki/REST-API#image)
    - [GET `/image/`](https://github.com/jsbroks/coco-annotator/wiki/REST-API#get-image)
    - POST `/image/`
    - [GET `/image/{id}`](https://github.com/jsbroks/coco-annotator/wiki/REST-API#get-imageid)
    - [DELETE `/image/{id}`](https://github.com/jsbroks/coco-annotator/wiki/REST-API#delete-imageid)`
    - [GET `/image/{id}/coco`](https://github.com/jsbroks/coco-annotator/wiki/REST-API#get-imageidcoco)
  - Annotation
    - GET `/annotation/`
    - POST `/annotation/`
    - GET `/annotation/{id}`
    - DELETE `/annotation/{id}`
  - Category
    - GET `/category/`
    - POST `/category/`
    - GET `/category/{id}`
    - DELETE `/category/{id}`
    - GET `/category/data`
  - Annotator
    - POST `/annotator/data`
    - GET `/annotator/data/{image_id}`
  - Dataset
    - GET `/dataset/`
    - POST `/dataset/`
    - GET `/dataset/data`
    - DELETE `/dataset/{id}`
    - POST `/dataset/{id}`
    - GET `/dataset/{id}/coco`
    - POST `/dataset/{id}/coco`
    - GET `/dataset/{id}/data`
  - Undo
    - DELETE `/undo/`
    - POST `/undo/`
    - GET `/undo/`

## Image

### GET `/image/`

Returns all images in the database.

#### Example

_Request:_
`curl -X GET "http://localhost:5000/api/image/"`

_Response:_
```JSON
[]
```

### GET `/image/{id}`

Returns an image with the provided ID. Image ID's are sequentially generated when the image object is created in the database.

| Augment | Required | Type | Default | Location | Description |
|:--------|----------|------|---------|----------|-------------|
| asAttachment| `false` | Boolean | `true` | URL paramter | Sends the image file with a `Content-Disposition: attachment` header |
| width | `false` | Integer | Image Width | URL paramter | Returns image with provided width (Maintains aspect ratio) |
| height | `false` | Integer | Image Height | URL paramter | Returns image with provided height (Maintains aspect ratio) |

#### Example

_Request:_
`curl -X GET "http://localhost:5000/api/image/1?asAttachment=true"`

_Response:_
```JSON
Binary Output
```

### DELETE `/image/{id}`

[Partial](https://github.com/jsbroks/coco-annotator/issues/16#issuecomment-424030556) deletes an image with the provided ID. Image ID's are sequentially generated when the image object is created in the database.

#### Example

_Request:_
`curl -X DELETE "http://localhost:5000/api/image/1`

_Response:_
```JSON
{
  "success": true
}
```

### GET `/image/{id}/coco`

Returns COCO format json which includes all annotations and categories.

#### Example

_Request:_
`curl -X GET "http://localhost:5000/api/image/4/coco`

_Response:_
```JSON
{
  "images": [
    {
      "id": 4,
      "path": "/data/datasets/Random_Dataset/Screenshot from 2018-10-15 19-20-24.png",
      "dataset_id": 2,
      "width": 653,
      "height": 303,
      "file_name": "Screenshot from 2018-10-15 19-20-24.png",
      "metadata": {}
    }
  ],
  "categories": [...],
  "annotations": [...]
}
```


## Annotation

## Category

## Annotator

## Dataset

## Undo