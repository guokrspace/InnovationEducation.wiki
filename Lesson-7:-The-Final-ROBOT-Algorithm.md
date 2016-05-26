## The smart algorithm
It finally works with a improved software algorithm.
- Step I: It first takes the image from the camera, then binarize it based on the color distance with the BLACK color.
```python
dist = img.colorDistance(Color.BLACK).dilate(2)
segmented = dist.binarize(80)
```
The following diagrams show how segmented(binarized) image looks like
![](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/goleft.png)
![](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/goright.png)

- Step II: Determine the line direction
It crops the segmented image vertically evenly into 6 parts. For each part, it looks for a blob which is a part of the black line. Based on the position of each blob, it generate an array of X value. Based on the delta of the X values in the array, it can determine the trend(Left o right) of the line.
![](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/algorithm.png)
For the details please look into the [code](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/CreeperRobot/CreeperOneEyeTwoLines.py).

- [The video shows how the robot works](https://github.com/guokrspace/InnovationEducation/blob/master/futureRestaurant/images/FollowRoad.MOV)