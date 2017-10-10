# ParkMaster: detecting cars using a Viola-Jones cascade classifier
(_PAGE UNDER CONSTRUCTION_)

ParkMaster[3] is an edge-based system for detecting parking spaces on the road (parallel to the road) using video analytics on the smartphone. In order to estimate the parking space availability, ParkMaster uses a cascade classifier (Viola-Jones)[1,2] to detect parked cars (on the phone) while the user is driving. Afterwards, ParkMaster counts the detected vehicles and then, by difference with the spots the road can host, it computes the number of parking spots that are still free.

Here we publish the Viola-Jones classifier that we used for car detection on the phone (for OpenCV 2.4) and the dataset we created to train such a classifier. If you are interested in having more details about ParkMaster, you can check the paper published at the second ACM/IEEE Symposium on Edge Computing (SEC 2017) with the title “ParkMaster: An in-vehicle, edge-based video analytics service for detecting open parking spaces in urban environments”[3].

You are more than welcome to use our classifier or our dataset. If you do, please cite our paper “**[ParkMaster: An in-vehicle, edge-based video analytics service for detecting open parking spaces in urban environments](https://pdfs.semanticscholar.org/1b1a/c84a90c66f94ccf9cdab833fcdd2bd85af79.pdf)**”[3]. Thank you!


## Viola-Jones classifier
In order to detect cars, ParkMaster uses the Viola-Jones feature-based cascade classier[1,2]. The provided classifier has been trained with 1,202 positive samples and 719 negative samples, resulting in 20 stages. If you want to skip the training phase and directly use the classifier, you can download it from [here](https://github.com/grassig/parkmaster/blob/master/classifier/) (otherwise, if you want to play with the training too, the section about the training set will follow).

To load the classifier, you just need to specify the path of the classifier when creating the CascadeClassifier (see the OpenCV documentation for more information about a CascadeClassifier)

`          
CascadeClassifier mJavaDetector = new CascadeClassifier("car_classifier  Path");
`

Once the classifier is loaded, you can start the detection on a frame. In this example, the frame "inputFrame" is given by Android API to access the camera feed.

`onCameraFrame(CvCameraViewFrame inputFrame){` 

....
 
`MatOfRect faces = new MatOfRect();`

`mClassifier.detectMultiScale(inputFrame, faces, scaleFactor, minNeigh, Objdetect.CASCADE_SCALE_IMAGE, minPixelSize, new Size()); `

scaleFactor and minNeigh affect the accuracy and the confidence of the detection. Please see OpenCV documentation (CascadeClassifier) to have more information about these parameters and pick the best values for your case.

Then, to analyze the results, you need to check faces, which stores a bounding boxes for each detected vehicle:

`for (int i=0; i <faces.toArray().length; i++ ){`

    Rect boundingBox = new Rect(faces.toArray()[i].x,faces.toArray()[i].y, faces.toArray()[i].width, faces.toArray()[i].height);

`}`

## Training the classifier: training set
If you are trying to detect cars but for some reasons the provided classifier doesn't work for you and you want to extend the training set or train a new classifier with different settings, here you can find the positive and negative samples used for the training.



https://github.com/grassig/parkmaster/blob/master/classifier/trainingSet/


## Samples of some detected cars
The classifier has been trained to detect cars that are parked on the road, while the user is driving, thus to detect vehicles seen from behind, with part of the vehicle's side visible, as in these pictures.

<img src="https://github.com/grassig/parkmaster/blob/master/detectionSamples/detectedCar16.png" width="500">
<img src="https://github.com/grassig/parkmaster/blob/master/detectionSamples/detectedCar20.png" width="500">
<img src="https://github.com/grassig/parkmaster/blob/master/detectionSamples/detectedCar161.png" width="500">
<img src="https://github.com/grassig/parkmaster/blob/master/detectionSamples/detectedCar200.png" width="500">
<img src="https://github.com/grassig/parkmaster/blob/master/detectionSamples/detectedCar364.png" width="500">



## Other projects
ParkMaster is one of the several projects we have been working on over the years. If you are interested in checking what we have done, please visit our research group website (link coming soon). We mainly work on Vehicular Networks, Named Data Networking, Edge Computing, Pollution sensors,  IoT …

### References
[1] R.Lienhart,J.Maydt. An extended set of haar-like features for rapid object detection. Proc. Conf. on Image Processing, vol. 1, I–900. IEEE, 2002

[2] P.Viola,M.Jones. Rapid object detection using a boosted cascade of simple features. Proc. of IEEE Conf. CVPR, vol. 1, I–511. IEEE, 2001.

[3] G. Grassi, P. Bahl, K. Jamieson, G. Pau.  ParkMaster: [An in–vehicle, edge–based video analytics service for detecting open parking spaces in urban environments](https://pdfs.semanticscholar.org/1b1a/c84a90c66f94ccf9cdab833fcdd2bd85af79.pdf). Proc. of IEEE/ACM Symposium on Edge Computing (SEC 2017)