FaceLockApp
FaceLockApp is a Python application for real-time face authentication and recognition using OpenCV and Haar Cascade classifiers.

Features
Collects face samples via webcam.

Detects and crops faces with Haar Cascade.

Trains and verifies faces for authentication.

All operations managed within a Jupyter Notebook.

Technologies
Python

OpenCV (opencv-contrib-python)

Numpy

Haar Cascade XML file

Getting Started
Installation

Install Python, then run these commands:

text
pip install opencv-python
pip install opencv-contrib-python
pip install numpy
Setup

Place FaceLockApp.ipynb, haarcascade_frontalface_default.xml, and required images in the same folder.

Usage

Launch Jupyter Notebook, open FaceLockApp.ipynb, and run cells sequentially to collect samples, train the model, and verify faces.

Notes
A working webcam is required for sample collection.

Restart Jupyter kernel after installing packages if needed.

For troubleshooting OpenCV errors, ensure opencv-contrib-python is installed.

Contributing
Feedback and suggestions are welcome! Feel free to open issues or pull requests.
