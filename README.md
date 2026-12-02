# Image Segmentation Using Thresholding Techniques in OpenCV

## Aim

To segment an image using Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding techniques using Python and OpenCV.

The program performs the following operations:

- Global Thresholding
- Adaptive Thresholding
- Otsu's Thresholding

## Software Used

- Anaconda – Python 3.7
- Jupyter Notebook / VS Code
- OpenCV (cv2)
- NumPy
- Matplotlib

## Algorithm

### Step 1:

Import the required libraries: OpenCV, NumPy, and Matplotlib.

### Step 2:

Load the input image using OpenCV.

### Step 3:

Convert the input image into grayscale format.

### Step 4: Global Thresholding

- Select a fixed threshold value.
- Apply thresholding to separate foreground and background pixels.
- Display the thresholded image.

### Step 5: Adaptive Thresholding

- Compute threshold values for small regions of the image.
- Apply Adaptive Mean Thresholding.
- Apply Adaptive Gaussian Thresholding.
- Display the segmented images.

### Step 6: Otsu's Thresholding

- Automatically determine the optimal threshold value.
- Apply Otsu's thresholding technique.
- Display the segmented image.

### Step 7:

Compare the results obtained from Global, Adaptive, and Otsu's thresholding methods.

## Program

## Developed By

**Name:** JANANI S

**Register No:** 212224230103

## Output

### Original Grayscale Image
~~~
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("car.jpg")
plt.imshow(cv2.cvtColor(img, cv2.COLOR_BGR2RGB))
plt.title("Original Image")
plt.axis("off")
plt.show()
~~~
<img width="341" height="511" alt="Screenshot 2026-12-02 160900" src="https://github.com/user-attachments/assets/ba06bfbe-a1e7-433e-860a-e879d581accc" />


~~~
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("car.jpg", cv2.IMREAD_GRAYSCALE)
plt.imshow(img, cmap="gray")
plt.title("Original Grayscale Image")
plt.axis("off")
plt.show()
~~~

<img width="337" height="507" alt="Screenshot 2026-12-02 160905" src="https://github.com/user-attachments/assets/28b926d1-947e-49e0-a14d-30365a51c32a" />


~~~
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("car.jpg", cv2.IMREAD_GRAYSCALE)
_, result = cv2.threshold(img, 127, 255, cv2.THRESH_BINARY)
plt.imshow(result, cmap="gray")
plt.title("Global Thresholding")
plt.axis("off")
plt.show()
~~~

<img width="350" height="512" alt="Screenshot 2026-12-02 160909" src="https://github.com/user-attachments/assets/013a909c-be9b-4cc2-9ace-e80a93d60099" />


~~~
import cv2
import matplotlib.pyplot as plt
img = cv2.imread("car.jpg", cv2.IMREAD_GRAYSCALE)
result = cv2.adaptiveThreshold(
    img, 255,
    cv2.ADAPTIVE_THRESH_GAUSSIAN_C,
    cv2.THRESH_BINARY,
    11, 2
)
plt.imshow(result, cmap="gray")
plt.title("Adaptive Thresholding")
plt.axis("off")
plt.show()
~~~
<img width="358" height="502" alt="Screenshot 2026-12-02 160931" src="https://github.com/user-attachments/assets/3134d560-1a06-4399-b22e-f46ca871d5a7" />


~~~

import cv2
import matplotlib.pyplot as plt
img = cv2.imread("car.jpg", cv2.IMREAD_GRAYSCALE)
_, result = cv2.threshold(
    img, 0, 255,
    cv2.THRESH_BINARY + cv2.THRESH_OTSU
)
plt.imshow(result, cmap="gray")
plt.title("Otsu's Thresholding")
plt.axis("off")
plt.show()
~~~
<img width="351" height="501" alt="Screenshot 2026-12-02 160927" src="https://github.com/user-attachments/assets/abbc01a6-78d1-402c-bf0e-530f0ccc37c8" />

## Result

Thus, image segmentation is successfully performed using **Global Thresholding, Adaptive Thresholding, and Otsu's Thresholding** techniques in OpenCV. 
