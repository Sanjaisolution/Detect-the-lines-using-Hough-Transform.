#  Lane Detection

##  Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.

---

## Learning Objective

* Understand each stage of image processing
* Learn how to build a complete computer vision pipeline
* Practice writing code in guided sections


##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Algorithm & Explanation

###  Step 1: Import Libraries

###  Step 2: Read the Image

###  Step 3: Convert to Grayscale

###  Step 4: Display Images

###  Step 5: Thresholding

###  Step 6: Region of Interest (ROI)

### Step 7: Edge Detection (Canny)

###  Step 8: Gaussian Blur

###  Step 9: Hough Transform

### Step 10: Lane Detection Logic

---

## Program:

##  Developed By

* **Name:**Sanjai R
* **Register No:** 212223040180

```
import cv2
import numpy as np
import matplotlib.pyplot as plt
# Step 2: Load the image using imread() from cv2 module
image = cv2.imread('me.jpg')  # Replace 'image.jpg' with your image path
# Step 3: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
# Step 4: Using Canny operator from cv2, detect the edges of the image
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150
# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')
# Step 5: Using the HoughLinesP(), detect line coordinates for every point in the image
# The parameters of HoughLinesP are: image, resolution, threshold, minLineLength, maxLineGap
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)
# Step 6: Using a for loop, draw the lines on the original image using the detected coordinates
# The lines variable contains the endpoints of the detected lines
if line is not None:
    x1, y1, x2, y2 = line.flatten()  # Unpacking the line coordinates
    cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 10)  # Draw green lines with thickness of 2
# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')

```

## Output

* Original image

<img width="306" height="410" alt="c3935653-bb56-4190-bb42-a2cb4b398992" src="https://github.com/user-attachments/assets/fd8fd843-b2f4-4788-9c60-8d4c72b53aea" />


* Grayscale image

<img width="306" height="410" alt="7bbb24bc-4826-417a-b186-9033f9aab57f" src="https://github.com/user-attachments/assets/f8d34a71-7b91-4aaa-a435-323d3dd53a8f" />


* Canny Edge Detector
  <img width="306" height="410" alt="7e1714e8-5297-4d05-ada9-a2bb1d2e5998" src="https://github.com/user-attachments/assets/6f121d08-5563-450e-bd1d-293f16c39111" />


* Result of Hough Transform

<img width="306" height="410" alt="65ffd613-333c-4a7d-ba86-19388fa2cf1b" src="https://github.com/user-attachments/assets/90e57ce0-5611-4c96-b764-8f1bba19f0d9" />


---


## Result

Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.

---
