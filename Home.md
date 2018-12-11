<p align="center"><img src="https://i.imgur.com/AA7IdbQ.png"></p>

---

- [What is COCO Annotator?](https://github.com/jsbroks/coco-annotator/wiki#what-is-coco-annotator)
- [What does COCO Annotator solve?](https://github.com/jsbroks/coco-annotator/wiki#what-does-coco-annotator-solve)
  - [Semi-automated Annotations](https://github.com/jsbroks/coco-annotator/wiki#semi-automated-annotations)
  - [Annotation of Disconnected Objects](https://github.com/jsbroks/coco-annotator/wiki#annotation-of-disconnected-objects)

## What is COCO Annotator?

COCO Annotator is a web-based image annotation tool designed for versatility and ease of use for efficiently label images to create training data for image localization and object detection. It provides many distinct features including the ability to label an image segment (or part of a segment), track object instances, labeling objects with disconnected visible parts, efficiently storing and export annotations in the well-know COCO format. Above all, _COCO Annotator_ automates the process of annotating images to allow rapid growth of datasets.


## What does COCO Annotator solve?
Computer vision systems have become significantly more efficient at tasks such as object detection, tracking, classification, and segmentation.  Many of those systems utilize supervised learning techniques and train on large datasets of annotated images. Hence efforts have now shifted to produced reliable datasets for training many of these computer vision systems. As these datasets grow, annotating the images becomes increasingly more challenging and the efficiency of the annotation tool used becomes more essential. Unfortunately, very few annotation tools address this need for efficiency and versatility. 

Several annotation tools are currently available, with most applications as a desktop installation. Once installed, users can manually define regions in an image and creating a textual description. Generally, objects can be marked by a bounding box, either directly, through a masking tool, or by marking points to define the containing area. _COCO Annotator_ allows users to annotate images using free-form curves or polygons and provides many additional features were other annotations tool fall short.

 - Directly export to COCO format
 - Segmentation of objects
 - Useful API endpoints to analyze data
 - Import datasets already annotated in COCO format
 - Annotated disconnected objects as a single instance
 - Labeling image segments with any number of labels simultaneously
 - Allow custom metadata for each instance or object
 - Magic wand/select tool
 - Generate datasets using google images

### Semi-automated Annotations

For cluttered images such as that in _Figure 1_, the image tends to be dense with many objects. In this figure, we can see numerous cars were the process to annotate each one becomes time-consuming. When tens of thousands such images need to be ground-truthed, an efficient annotation tool becomes more pressing. For starters, some type of semi-automatic marking of the image segments may be helpful in speeding up the annotation process. 

<p align="center"><img width="400" src="https://akm-img-a-in.tosshub.com/indiatoday/images/story/201412/traffic-snarls-2_650_122914113653.jpg"></p>
<p align="center">Figure 1: Traffic on an highway in Delhi</p>

This problem is solved through the use of two different methods. A tool called Magic Wand uses the flood fill algorithm to create a selection of pixels similar in color and shade. The second method allows users to configure external API call to a semi-trained model which then applies annotations return from the request.

### Annotation of Disconnected Objects

Annotated objects are not required to be composed of continuous segments. For example, if a car is partially blocked by a tree. The disjoint visible parts can be annotated as part of a single car without including the tree.

<p align="center"><img width="600" src="https://i.imgur.com/5OZOZ4K.jpg"></p>
<p align="center">Figure 2: Annotation of a single car object with visual disconnected parts</p>
