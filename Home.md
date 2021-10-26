# Welcome to the BarelangFC-Vision wiki!

BarelangFC robot vision is using a yolo deep learning to get a custom object detection like to detect ball, goal, and other obstacle
To get a result the vision we must do this following step : 
1. Install all requirements and library
1. Get image data
1. Train / learning data
1. Demo / using data to robot

## First you must install all requairements and dependencies on this [link](https://robocademy.com/2020/05/01/a-gentle-introduction-to-yolo-v4-for-object-detection-in-ubuntu-20-04/) like:
- CMake
- Python
- Cuda
- OpenCV
- cuDNN
- ZED SDK (if using ZED Camera) to install sdk you can get from this [link](https://www.stereolabs.com/developers/release/)

## Get data and Labelling
Using python file getData.py run the code
``` 
python getData.py 
``` 
and yolo mark to get labelling or marking the custom object you can get:
```
git clone https://github.com/AlexeyAB/Yolo_mark.git
```


## After install all requirements you can get or clone from 
``` 
git clone https://github.com/AlexeyAB/darknet.git
```

