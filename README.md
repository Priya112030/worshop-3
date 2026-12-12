# Workshop-3

# Edge Detection Using Gaussian Blur and Canny Edge Detection

### Name : Priya B
### Reg no : 212224230208

## Aim
To detect the edges of an image using Gaussian Blur and the Canny Edge Detection technique in Python with OpenCV.

## Software Required

1. Python
   
2. OpenCV (cv2)

3. Matplotlib

4. Jupyter Notebook / Anaconda

## Algorithm

1. Import the required libraries, OpenCV and Matplotlib.

2. Read the input image (pic2.jpeg) in grayscale format.

3. Apply Gaussian Blur with a kernel size of (5,5) to reduce noise and smooth the image.

4. Apply the Canny Edge Detection algorithm with threshold values 50 and 150.

5. Create a figure to display the original image and detected edges side by side.

6. Display both images using Matplotlib.

7. Observe the edges detected in the output image.

## Program
```
import cv2
import matplotlib.pyplot as plt

img = cv2.imread('pic2.jpeg',cv2. IMREAD_GRAYSCALE)

blurred =cv2.GaussianBlur(img, (5,5),0)

edges = cv2.Canny(blurred, 50, 150)

plt.figure(figsize=(10,5))
plt.subplot(121),plt.imshow(img, cmap='gray')
plt. title('Original Image'), plt.axis('off')
plt.subplot(122),plt.imshow(edges, cmap='gray')
plt. title('Detected Edges'), plt.axis('off')
plt. show()

```

## Output
<img width="650" height="362" alt="image" src="https://github.com/user-attachments/assets/6384fcaa-243e-4e16-a17b-7b7b977de8fb" />


## Result
Thus, the edges of the input image were successfully detected using Gaussian Blur and the Canny Edge Detection technique. The output displays the original grayscale image and its corresponding detected edges.
