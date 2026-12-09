# HOUGH-TRANSFORM

##  Aim

To implement a basic lane detection pipeline using OpenCV by completing missing code segments at specified locations.


##  Software Used

* Anaconda – Python 3.7
* Jupyter Notebook / VS Code
* OpenCV (cv2)
* NumPy
* Matplotlib

---

##  Algorithm & Explanation


1. Start the program and import the required libraries: OpenCV, NumPy and Matplotlib.
2. Load the input image using the `cv2.imread()` function.
3. Convert the input image into a grayscale image using `cv2.cvtColor()`.
4. Display the original input image and grayscale image using Matplotlib.
5. Apply the Canny edge detection algorithm using `cv2.Canny()` with threshold values 50 and 150.
6. Display the detected edges using Matplotlib.
7. Apply the Probabilistic Hough Transform using `cv2.HoughLinesP()` with suitable parameters to detect straight lines.
8. Extract the starting and ending coordinates of the detected lines using a for loop.
9. Draw the detected lines on the original image in green colour with a thickness of 2 pixels using `cv2.line()`.
10. Display the final Hough Transform result using Matplotlib and stop the program.



---

### Developed By

**Name** : MOHAMMED JASITH J
**Reg No** : 212225230180

###  Step 1: Import Libraries

```python
import cv2
import numpy as np
import matplotlib.pyplot as plt
```

---

###  Step 2: Read the Image

```python
# Step 2: Load the image using imread() from cv2 module
image = cv2.imread('ASHFAK.png')  # Replace 'image.jpg' with your image path
```

---

###  Step 3: Convert to Grayscale

```python

# Step 3: Convert the image to grayscale
gray_image = cv2.cvtColor(image, cv2.COLOR_BGR2GRAY)

```

---

###  Step 4: Display Images

```python
# Input image and grayscale image
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Convert image to RGB for displaying
plt.title("Input Image")
plt.axis('off')
```
```python
plt.imshow(gray_image, cmap='gray')
plt.title("Grayscale Image")
plt.axis('off')
```



---

### Step 7: Edge Detection (Canny)

```python
# Step 4: Using Canny operator from cv2, detect the edges of the image
edges = cv2.Canny(gray_image, 50, 150)  # Canny edge detection with threshold values 50 and 150
# Canny Edge Detector output
plt.imshow(edges, cmap='gray')
plt.title("Canny Edge Detector")
plt.axis('off')
```


---

###  Step 9: Hough Transform

```python
# Step 5: Using the HoughLinesP(), detect line coordinates for every point in the image
# The parameters of HoughLinesP are: image, resolution, threshold, minLineLength, maxLineGap
lines = cv2.HoughLinesP(edges, 1, np.pi / 180, 100, minLineLength=50, maxLineGap=10)
# Step 6: Using a for loop, draw the lines on the original image using the detected coordinates
# The lines variable contains the endpoints of the detected lines
for line in lines:
    x1, y1, x2, y2 = line # Unpacking the line coordinates
    cv2.line(image, (x1, y1), (x2, y2), (0, 255, 0), 2)  # Draw green lines with thickness of 2
# Display the result of Hough Transform (Image with lines)
plt.imshow(cv2.cvtColor(image, cv2.COLOR_BGR2RGB))  # Image with lines drawn
plt.title("Result of Hough Transform")
plt.axis('off')
```

---


##  Expected Output

* Original image

<img width="410" height="520" alt="image" src="https://github.com/user-attachments/assets/610929b7-f7ab-4f62-b593-93a3f55bd9af" />



* Grayscale image

<img width="411" height="528" alt="image" src="https://github.com/user-attachments/assets/ceffd0c6-6970-49e6-bdcc-9e4832f84902" />



* Edge detected image

<img width="406" height="542" alt="image" src="https://github.com/user-attachments/assets/483926e3-795d-49b0-adf5-dc302a251cdb" />


* Final of Hough Transform

<img width="387" height="530" alt="image" src="https://github.com/user-attachments/assets/0ff2c2fb-c4cc-4a33-8bcb-91589b70965d" />




## Result

Thus, the lane detection pipeline is successfully implemented by completing the missing code sections. The system detects and highlights lane lines effectively.

---

