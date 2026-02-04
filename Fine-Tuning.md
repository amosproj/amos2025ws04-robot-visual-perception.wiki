# Prerequisites

Currently our video processing pipeline needs two models:

- Object Detection / Segmentation
- Depth Estimation

The former model outputs a list of Items which consists of a location, a general confidence and a probability for each class id. 
The latter outputs a depth map for down scaled version of the image frame.

The mapping of the class ids depends on the data used to train the model.
The depth map also depends on the training data (e.g. a model trained with indoor images performs better indoors and vice versa)

The primary models we have tested and used were:

- Yolo for object detection
- MiDaS for depth estimation

# Training and Fine Tuning

## Yolo

Training / Fine Tuning Yolo models is pretty straight forward, I would probably just follow their guides and use their pre existing tools for most usecases: https://docs.ultralytics.com/modes/train/#multi-gpu-training

## MiDaS

As this model is not as popular and well established like Yolo, there is less documentation and tools for it. I've found a lot of issues about user requesting the code used for training:

- https://github.com/isl-org/MiDaS/issues/175
- https://github.com/isl-org/MiDaS/issues/133
- https://github.com/isl-org/MiDaS/issues/43
- https://github.com/isl-org/MiDaS/issues/44

None of these issues are answered and there is no training specific code inside the repository. There is however https://github.com/isl-org/ZoeDepth which is based on MiDaS and has python code to train/fine-tune the model: https://github.com/isl-org/ZoeDepth/blob/main/train_mono.py. But using that is most likely not as straight forward as doing the same for the yolo models.


 



