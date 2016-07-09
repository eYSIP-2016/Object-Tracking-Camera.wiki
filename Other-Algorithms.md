# Matrioska Tracker:
* It uses keypoint matching in the object and other frames to track the object and uses learning and pruning approach to improve tracking.
* At first it detects keypoints and descriptors in the object using two or three keypoints detection methods.
* Then does the same thing in the next frame.
* Learns keypoints.
* Then it uses K-nearest neighbor search between keypoints.
* Then uses some outlier filters to remove false keypoints.
* Then estimates scale to draw bounding box.

The detailed description can be found in this [[research paper|http://www.cv-foundation.org/openaccess/content_cvpr_workshops_2014/W18/papers/Maresca_The_Matrioska_Tracking_2014_CVPR_paper.pdf]]

The python code can be found  [here](https://github.com/eYSIP-2016/Object-Tracking-Camera/tree/master/Extra%20modules/Matrioska%20Tracker). which is under progress.

# Tracking by SIFT, SURF feature matching, homography
* It also uses keypoint matching between object and frames to track the object.
* At first it detects keypoints and descriptors in the object using Scale-Invariant Feature Transform (SIFT) and Speeded-Up Robust Features(SURF) methods.
* Combines both keypoints and descriptors.
* Does same in next frame.
* Then it does Fast Approximate Nearest Neighbor Search of keypoints between frame and object.
* Then it does some outlier filtering
* Then it does homography
* Then form rectangle.

Working code in Python and OpenCV can be found [here](https://github.com/eYSIP-2016/Object-Tracking-Camera/tree/master/Extra%20modules/Tracking%20by%20SIFT%2C%20SURF%20feature%20matching%2C%20homography)

# Tracking Learning Detection
* It uses Lucas Kanade optical flow algorithm for tracking of the object.
* It uses correlation filter for detection of the object in each frame.
* It uses learning of image patches to improve tracking of the object.

The detailed explanation can be found in this [[research paper|http://kahlan.eps.surrey.ac.uk/featurespace/tld/Publications/2011_tpami]]

The source code in C++ and OpenCV and Windows executable file can be found [here](https://github.com/eYSIP-2016/Object-Tracking-Camera/tree/master/Extra%20modules/Tracking%20Learning%20Detection)

# Consensus-based Matching and Tracking of Keypoints for Object Tracking
* It uses feature detection and matching for tracking.
* At first it detects features and descriptors in Region of Interest.
* Then detects features and descriptors in next frame.
* It matches both the features.
* Then it tracks the object using Lucas Kanade Optical flow and previous matched keypoints.
* Then it estimates scale and rotation of the object.
* Then each good keypoint votes for center.
* Then it create bounding box based on consensus.

The detailed explanation can be found in this [[research paper|http://www.gnebehay.com/cmt/]]

The source code using Python and OpenCV can be found [here](https://github.com/eYSIP-2016/Object-Tracking-Camera/tree/master/Extra%20modules/Consensus-based%20Matching%20and%20Tracking%20of%20Keypoints%20for%20Object%20Tracking)