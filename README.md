# Ex.No:07-Record-HOUGH TRANSFORM

##  Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.


##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Algorithm 
### Step1:

Import all the necessary modules for the program.
### Step2:

Load a image using imread() from cv2 module.
### Step3:

Convert the image to grayscale.
### Step4:

Using Canny operator from cv2,detect the edges of the image.
### Step5:

Using the HoughLinesP(),detect line co-ordinates for every points in the images.Using For loop,draw the lines on the found co-ordinates.Display the image.
## Program 
## Developed By
## Name: GOKUL S
## Reg.No:212224240045

### Input image and grayscale image
```py
import cv2
import numpy as np
import matplotlib.pyplot as plt
image = cv2.imread('WhatsApp Image 2026-10-24 at 3.32.56 PM.jpeg') 
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
edges = cv2.Canny(gray_image, 50, 150)
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)
laplacian = cv2.Laplacian(gray_image, cv2.CV_64F)
plt.imshow(laplacian, cmap='gray')
plt.title('Laplacian Edge Detection')
plt.axis('off')
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  
plt.title("Result of Hough Transform")
plt.axis('off')
```
## output

<img width="302" height="410" alt="download" src="https://github.com/user-attachments/assets/388284d4-1062-4aa5-8330-f5299d36a201" />

<img width="302" height="410" alt="download" src="https://github.com/user-attachments/assets/a5f45b28-5440-4731-b165-a519b5f4aaea" />

<img width="302" height="410" alt="download" src="https://github.com/user-attachments/assets/aae4be82-41e9-461b-9662-bf240db3ab49" />

<img width="302" height="410" alt="download" src="https://github.com/user-attachments/assets/368b421d-cb40-4fd4-9c85-9d1bd13730b7" />

## Result

Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.
