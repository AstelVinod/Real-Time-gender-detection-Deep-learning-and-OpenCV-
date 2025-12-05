This repository introduces a Real-Time Gender Classification System built by integrating Deep Learning with Computer Vision.
The project employs a Convolutional Neural Network (CNN), trained using TensorFlow/Keras on a custom dataset of labeled facial
images to ensure high classification accuracy. The live video pipeline is managed by OpenCV, which utilizes cvlib for rapid face 
detection within the webcam stream. The detected Region of Interest (ROI) is then preprocessed and passed to the trained CNN for inference, 
with the resulting gender label and confidence score overlayed directly onto the video output. This end-to-end system demonstrates the development of a robust,
low-latency application capable of deploying static deep learning models into dynamic, real-world environments, achieving an initial validation accuracy.
