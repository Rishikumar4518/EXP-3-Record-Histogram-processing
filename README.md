# EX NO: Histogram-of-an-images

# **Name:**  RISHI KUMAR E V 

# **Register Number:** 212225230227


## Aim

To obtain a histogram for finding the frequency of pixels in an image with pixel values ranging from 0 to 255. Also, write a Python program using OpenCV to perform histogram equalization.

## Software Required

- Anaconda - Python 3.7
- OpenCV
- NumPy
- Matplotlib

## Algorithm

### Step 1
Read the grayscale and color images using the `cv2.imread()` function.

### Step 2
Display the grayscale and color images using the `imshow()` function.

### Step 3
Use the `cv2.calcHist()` function to calculate the frequency of pixel intensities in the grayscale image.

### Step 4
Use the `cv2.calcHist()` function to calculate the histograms of the Blue, Green, and Red channels of the color image.

### Step 5
Plot and display the histograms of the grayscale image and color image.

## Program

**Developed By:** RISHI KUMAR E V

**Register Number:** 212225230227

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt

img = cv2.imread('sv.jpeg', cv2.IMREAD_GRAYSCALE)

plt.imshow(img, cmap='gray')
plt.title('Original Image')
plt.show()

plt.hist(img.ravel(),256,range = [0, 256]);
plt.title('Original Image')
plt.show()

img_eq = cv2.equalizeHist(img)

plt.hist(img_eq.ravel(), 256, range = [0, 256])
plt.title('Equalized Histogram')

plt.imshow(img_eq, cmap='gray')
plt.title('Original Image')
plt.show()

img = cv2.imread('sv.jpeg', cv2.IMREAD_COLOR)
img_hsv = cv2.cvtColor(img, cv2.COLOR_BGR2HSV)
img_hsv[:,:,2] = cv2.equalizeHist(img_hsv[:, :, 2])
img_eq = cv2.cvtColor(img_hsv, cv2.COLOR_HSV2BGR)
plt.imshow(img_eq[:,:,::-1]); plt.title('Equalized Image');plt.show()

plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized');plt.show()

plt.figure(figsize = (20,10))
plt.subplot(221); plt.imshow(img[:, :, ::-1]); plt.title('Original Color Image')
plt.subplot(222); plt.imshow(img_eq[:, :, ::-1]); plt.title('Equalized Image')
plt.show()

plt.figure(figsize = [15,4])
plt.subplot(121); plt.hist(img.ravel(),256,range = [0, 256]); plt.title('Original Image')
plt.subplot(122); plt.hist(img_eq.ravel(),256,range = [0, 256]); plt.title('Histogram Equalized')
```

## Output

### Input Grayscale Image
<img width="496" height="555" alt="image" src="https://github.com/user-attachments/assets/c342f3df-6a1c-4d52-83db-b294a36afa86" />



### Input Grayscale Image Range

<img width="728" height="565" alt="image" src="https://github.com/user-attachments/assets/57c52fc7-e6b3-4622-b76e-e597ee61ebb9" />


### Input Grayscale Image Equalized Histogram
<img width="742" height="543" alt="image" src="https://github.com/user-attachments/assets/e9e0aa8e-d64c-44b8-8799-061b2bcd293f" />




### Histogram of Grayscale Image and Color Image Channels

### Original Image
<img width="463" height="550" alt="image" src="https://github.com/user-attachments/assets/51635d1f-1af8-4a6b-859c-6d6bbcf7f0c1" />



### Equalized Image

<img width="470" height="543" alt="image" src="https://github.com/user-attachments/assets/9e1097fe-50e2-47fd-8563-2e32c0289b55" />


### Equalized Histogram
<img width="757" height="561" alt="image" src="https://github.com/user-attachments/assets/7adfefab-d0db-4c57-a81d-a4897e7f5494" />



### Final Output of Original Image and Equalized 
<img width="885" height="331" alt="image" src="https://github.com/user-attachments/assets/6918d416-c772-4a28-a30e-7e0833c8e3ba" />



### Final Output of Original Image and its Histogram Equalized

<img width="902" height="316" alt="image" src="https://github.com/user-attachments/assets/98e124d9-9490-47a0-9089-f983c5e8ee9a" />


## Result

Thus, the histogram showing the frequency of pixel intensities ranging from 0 to 255 was obtained for the grayscale image and the color image using OpenCV.
