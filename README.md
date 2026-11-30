# Image-Handling-and-Pixel-Transformations-Using-OpenCV 

## AIM:
Write a Python program using OpenCV that performs the following tasks:

1) Read and Display an Image.  
2) Adjust the brightness of an image.  
3) Modify the image contrast.  
4) Generate a third image using bitwise operations.

## Software Required:
- Anaconda - Python 3.7
- Jupyter Notebook (for interactive development and execution)

## Algorithm:
### Step 1:
Load an image from your local directory and display it.

### Step 2:
Create a matrix of ones (with data type float64) to adjust brightness.

### Step 3:
Create brighter and darker images by adding and subtracting the matrix from the original image.  
Display the original, brighter, and darker images.

### Step 4:
Modify the image contrast by creating two higher contrast images using scaling factors of 1.1 and 1.2 (without overflow fix).  
Display the original, lower contrast, and higher contrast images.

### Step 5:
Split the image (boy.jpg) into B, G, R components and display the channels

## Program Developed By:
- **Name:** MIDHUN S 
- **Register Number:** 212224230158

  ### Ex. No. 01

1. Read the image ('Eagle_in_Flight.jpg') using OpenCV imread() as a grayscale image.
```PYTHON
import cv2
import matplotlib.pyplot as plt
```

Read the image using OpenCV
```
img = cv2.imread('VIN.jpeg', cv2.IMREAD_COLOR)
```
Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)#
```
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```
Display the image using Matplotlib
```
plt.imshow(img_rgb, cmap='viridis')  # You can change 'viridis' to another cmap or use None for RGB images
plt.title("Original Image")
plt.axis('off')  # Removes axis ticks and labels
plt.show()
```
Load the image
```
image = cv2.imread('VIN.jpeg')
```
Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
```
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img_rgb.shape
(1536, 941, 3)
```
Draw a line from top-left to bottom-right
```
line_img = cv2.line(img_rgb, (0, 0), (768, 600), (255, 0, 0), 2) # cv2.line(image, start_point, end_point, color, thickness)
plt.imshow(line_img, cmap='viridis')  
plt.title("Image with Line")
plt.axis('off')  
plt.show()
```
Load the image
```
image = cv2.imread('VIN.jepg')
```
Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
```
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img_rgb.shape
(1536, 941, 3)
circle_img = cv2.circle(img_rgb,(400,300),150,(255,0,0),10) # cv2.circle(image, center, radius, color, thickness)
plt.imshow(circle_img, cmap='viridis')  
plt.title("Image with Circle")
plt.axis('off')  
plt.show()
```
Load the image
```
image = cv2.imread('VIN.jpeg')
```
Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
```
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
img.shape
(1536, 941, 3)
```
Draw a rectangle around the Whole image
```
rectangle_img = cv2.rectangle(img_rgb, (0, 0), (768, 600), (0, 0, 255), 10)  # cv2.rectangle(image, start_point, end_point, color, thickness)
plt.imshow(rectangle_img, cmap='viridis')  
plt.title("Image with Rectangle")
plt.axis('off')  
plt.show()
```

Load the image
```
image = cv2.imread('VIN.jpeg')
```
Convert BGR (OpenCV's default) to RGB (Matplotlib's expected color order)
```
img_rgb = cv2.cvtColor(img, cv2.COLOR_BGR2RGB)
```
Add text to the image
```
text_img = cv2.putText(img_rgb, "Opencv Drawing", (10, 35), cv2.FONT_HERSHEY_SIMPLEX, 1, (255, 255, 255), 10)  ## cv2.putText(image, text, position, font, font_scale, color, thickness)
plt.imshow(text_img, cmap='viridis')  
plt.title("Image with Text")
plt.axis('off')  
plt.show()
```
Load the image
```
image = cv2.imread('VIN.jpeg') 
image_rgb = cv2.cvtColor(image, cv2.COLOR_BGR2RGB)
```



## Output:

## original image
<img width="551" height="325" alt="image" src="https://github.com/user-attachments/assets/36b3a4a4-3c3a-4430-99cd-a41dd946720a" />


## Image with Line
<img width="623" height="321" alt="image" src="https://github.com/user-attachments/assets/5ed86bb4-b1a2-499e-972b-d66549941ac4" />


## Image with Circle
<img width="575" height="336" alt="image" src="https://github.com/user-attachments/assets/1daa9366-34f3-4745-a4ab-79777771f611" />


## Image with Rectangle
<img width="586" height="328" alt="image" src="https://github.com/user-attachments/assets/b1b08897-84b7-4cde-9c93-ad86885fbe1f" />


## Image with Text
<img width="602" height="327" alt="image" src="https://github.com/user-attachments/assets/5160342a-0eb2-48a2-86c8-a2f7c5ae9ee2" />

## Original RGB Image
<img width="617" height="325" alt="image" src="https://github.com/user-attachments/assets/b89afb2d-3612-47f1-bad7-948858152ec5" />


## HSV Image
<img width="582" height="330" alt="image" src="https://github.com/user-attachments/assets/5c3f0876-6235-4a78-9c96-0a5a126ac306" />


## Grayscale Image
<img width="572" height="318" alt="image" src="https://github.com/user-attachments/assets/2ab5fd5b-41f9-47ca-a823-2c4194d7b40f" />


## HSV to RGB Image
<img width="547" height="315" alt="image" src="https://github.com/user-attachments/assets/b257c5cd-5ad3-4772-91b5-52d89b76fecb" />


## Image with 300x300 White Block
<img width="603" height="322" alt="image" src="https://github.com/user-attachments/assets/eb449dc6-6ed2-4f28-8f3f-43ebc8bea140" />


## Resized Image (Half Size)
<img width="605" height="417" alt="image" src="https://github.com/user-attachments/assets/6302c050-e158-4b2a-828a-2317df350335" />


## Cropped Region of Interest (ROI)
<img width="436" height="412" alt="image" src="https://github.com/user-attachments/assets/490231a2-b267-4b7d-b52d-7d052c8b3e56" />


## Flipped Horizontally
<img width="537" height="325" alt="image" src="https://github.com/user-attachments/assets/6e58e9d2-6ccd-4380-a155-b87fef4d1b2a" />

## Flipped Vertically
<img width="618" height="321" alt="image" src="https://github.com/user-attachments/assets/19132250-a750-486a-96a2-7647a8dc4ea9" />



## Result:
Thus, the images were read, displayed, brightness and contrast adjustments were made, and bitwise operations were performed successfully using the Python program.

