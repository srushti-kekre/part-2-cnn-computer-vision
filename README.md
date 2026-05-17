# Part 2: Computer Vision Problem Formulation and CNN Prototype

## Project Overview

This repository contains Part 2 of the assignment: **Computer Vision Problem Formulation and CNN Prototype**.

The objective of this project is to formulate a computer vision problem using an image-based dataset and build a basic CNN model prototype to solve it. The focus is on understanding how Convolutional Neural Networks use convolution layers, pooling layers, activation functions, flattening, and dense layers to learn visual patterns from images.

The dataset contains product images grouped into four classes:

- `dent`
- `normal`
- `scratch`
- `stain`

The goal is to classify each product image into one of these four categories.

---

## Repository Structure

```text
part-2-cnn-computer-vision/
│
├── README.md
├── notebook.ipynb
├── requirements.txt
├── sample_predictions/
│   └── prediction_outputs.png
└── results/
    ├── accuracy_loss_curves.png
    └── confusion_matrix.png
```

---

## Dataset

The dataset used for this project is provided through the shared assignment Google Drive folder.

Dataset source:
https://drive.google.com/drive/folders/1akV6po4Nrgkc3yQrJkzA6cJlV-wBvUYs?usp=sharing

The image dataset is expected to be arranged in the following folder structure:

```text
images/
├── dent/
├── normal/
├── scratch/
└── stain/
```

Each folder represents one image class. The image files inside each folder are treated as belonging to that class.

The dataset folder may also contain system files such as `.DS_Store`. These files are ignored during dataset exploration and model preparation.

The dataset files are not uploaded to this repository as per the assignment instruction. Please download the dataset from the shared Google Drive folder before running the notebook.

---

## Task 1: Problem Identification

This project is formulated as an **image classification** problem.

The dataset contains product images divided into four classes: `dent`, `normal`, `scratch`, and `stain`. Each image belongs to one of these categories. The task is to train a CNN model that can look at an input image and predict the correct class.

This is an image classification problem because the model only needs to classify the whole image into one label. It does not need to locate the exact defect area using bounding boxes or mark defect pixels.

Object detection or segmentation is not suitable here because the dataset provides only image-level labels and does not include bounding boxes or pixel-level masks.

---

## Task 2: Dataset Exploration

The dataset was explored by reading the class folders inside the `images/` directory.

The exploration included:

- Number of classes
- Number of images per class
- Sample images from each class
- Image dimensions
- Class imbalance check

The four classes identified in the dataset were:

```text
dent, normal, scratch, stain
```

Sample images were displayed to visually inspect how the classes differ from each other. Image dimensions were checked because CNN models require all images to have a fixed input shape.

The number of images in each class was also analyzed to check if the dataset was balanced or imbalanced. If a class has significantly fewer images, the model may perform better on majority classes and weaker on minority classes.

---

## Task 3: Image Preprocessing

The image dataset was prepared for CNN training using TensorFlow/Keras utilities.

The preprocessing steps included:

- Resizing all images to a fixed size of `128 × 128`
- Loading images from folder names as class labels
- Splitting the dataset into training and validation/testing sets
- Normalizing pixel values from `0–255` to `0–1`
- Applying basic image augmentation
- Optimizing dataset loading using cache, shuffle, and prefetch

A fixed image size was required because CNN models expect all input images to have the same dimensions.

Pixel normalization was applied because neural networks train better when input values are small and consistent.

Basic augmentation was used to improve generalization. The augmentation included horizontal flipping, slight rotation, and zooming.

---

## Task 4: CNN Model Creation

A basic CNN model was created using TensorFlow/Keras.

The model included:

- Data augmentation layer
- Convolution layers
- ReLU activation function
- MaxPooling layers
- Flatten layer
- Dense layer
- Dropout layer
- Softmax output layer

The output layer contains four neurons because there are four classes in the dataset.

Softmax activation was used in the output layer because this is a multi-class classification problem.

The model was compiled using:

- Optimizer: `Adam`
- Loss function: `Categorical Crossentropy`
- Metric: `Accuracy`

---

## Task 5: Model Training and Evaluation

The CNN model was trained using the training dataset and evaluated using the validation/testing dataset.

The evaluation included:

- Training accuracy and loss
- Validation accuracy and loss
- Testing performance
- Confusion matrix
- Sample predictions on test images

The accuracy and loss curves were saved in:

```text
results/accuracy_loss_curves.png
```

The confusion matrix was saved in:

```text
results/confusion_matrix.png
```

Sample predictions were saved in:

```text
sample_predictions/prediction_outputs.png
```

These outputs help understand how well the CNN model learned visual patterns and how accurately it classified unseen images.

---

## Task 6: CNN Concept Explanation

### What is Convolution?

Convolution is the process of applying small filters, also called kernels, over an image to detect visual patterns.

A filter moves across the image and extracts important features such as edges, corners, lines, textures, stains, scratches, or dents. In the earlier layers, the CNN usually learns simple patterns like edges. In deeper layers, it learns more complex patterns related to the actual object or defect.

In this project, convolution helps the model learn visual differences between normal products and defective products.

### Why is Pooling Used?

Pooling is used to reduce the size of feature maps while keeping the most important information.

MaxPooling selects the strongest feature from a small region of the image. This reduces computation and helps the model focus on the most important visual patterns.

Pooling also makes the model more stable because small changes in the position of a scratch, stain, or dent will not completely change the model’s understanding of the image.

### Why is ReLU Commonly Used in CNNs?

ReLU stands for Rectified Linear Unit. It is commonly used because it helps the model learn non-linear patterns efficiently.

Images contain complex patterns, and the relationship between pixels and classes is not simple or linear. ReLU allows the CNN to learn these complex visual relationships.

ReLU is also computationally simple and helps reduce the vanishing gradient problem compared to some older activation functions.

### Why are CNNs Better Than Regular Feed-Forward Networks for Image Data?

CNNs are better for image data because they are designed to understand spatial patterns.

A regular feed-forward neural network treats every pixel as a separate input and does not naturally understand nearby pixel relationships. This can lead to too many parameters and poor learning of image structure.

CNNs use convolution filters to learn local patterns such as edges, textures, and shapes. They reuse the same filters across the image, which reduces the number of parameters and improves learning.

For image tasks like detecting dents, scratches, stains, or normal surfaces, CNNs are more suitable because they can learn visual features directly from the image.

---

## Task 7: Business Use Case Mapping

### Domain Selected: Manufacturing

This type of computer vision solution can be used in the manufacturing industry for automated product quality inspection.

In a manufacturing setup, products often need to be checked for defects before they are packed or shipped. Manual inspection can be time-consuming, inconsistent, and difficult to scale when production volume is high.

A CNN-based image classification system can help classify product images into categories such as:

- Normal product
- Dent defect
- Scratch defect
- Stain defect

This can help the quality team quickly identify defective products and separate them from acceptable products.

### Business Benefits

The solution can provide the following business benefits:

- Faster inspection process
- Reduced manual checking effort
- More consistent quality control
- Early detection of product defects
- Lower chances of defective products reaching customers
- Better production monitoring and reporting

### Practical Example

A camera can be placed near the production line to capture product images. The trained CNN model can classify each product image as normal, dented, scratched, or stained. If a defect is detected, the system can flag the product for manual review or removal from the line.

This improves operational efficiency and supports better quality assurance.

---

## Results

The expected output files are:

```text
results/accuracy_loss_curves.png
results/confusion_matrix.png
sample_predictions/prediction_outputs.png
```

The accuracy and loss curves show how the model performed during training.

The confusion matrix shows how well the model classified each class.

The sample prediction output shows actual and predicted labels for selected test images.

---

## How to Run the Project

1. Clone or download this repository.
2. Download the dataset from the shared Google Drive folder.
3. Place the image dataset folder in the project directory using this structure:

```text
images/
├── dent/
├── normal/
├── scratch/
└── stain/
```

4. Install the required libraries:

```bash
pip install -r requirements.txt
```

5. Open and run the notebook:

```text
notebook.ipynb
```

6. Check the `results/` and `sample_predictions/` folders for saved outputs.

---

## Libraries Used

- pandas
- numpy
- matplotlib
- pillow
- scikit-learn
- tensorflow

---

## Conclusion

This project demonstrates how a CNN can be used for a basic computer vision classification task. The dataset was formulated as a multi-class image classification problem, and a CNN prototype was built to classify product images into dent, normal, scratch, and stain categories.

The project helped demonstrate how convolution layers learn visual patterns, how pooling reduces feature map size, how ReLU supports non-linear learning, and how dense layers help make the final classification decision.

In a real-world manufacturing environment, this type of CNN-based solution can support automated quality inspection and improve consistency, speed, and reliability in defect detection.
