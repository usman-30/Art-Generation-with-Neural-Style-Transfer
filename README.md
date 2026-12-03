
# Art Generation with Neural Style Transfer

## Project Overview

This project implements **Neural Style Transfer (NST)** using deep learning and convolutional neural networks.

Neural Style Transfer combines the content of one image with the artistic style of another image to generate a new artistic image.

The project uses a pretrained VGG-19 model to extract content and style features and generates artistic images through optimization.

## Objectives

- Understand Neural Style Transfer.
- Extract content and style features using a CNN.
- Implement content and style loss functions.
- Generate artistic images by combining two images.
- Explore deep learning applications in computer vision.

## Technologies Used

- Python
- TensorFlow
- NumPy
- Matplotlib
- Pillow (PIL)
- VGG-19
- Jupyter Notebook

## Project Structure

```text
W4A2/
│
├── Art_Generation_with_Neural_Style_Transfer.ipynb
├── nst_utils.py
├── public_tests.py
├── images/
├── output/
├── pretrained-model/
└── README.md
```

## How It Works

1. Load the content image.
2. Load the style image.
3. Extract features using the pretrained VGG-19 network.
4. Calculate content loss.
5. Calculate style loss using Gram matrices.
6. Combine the losses.
7. Optimize the generated image.
8. Save the final artistic image.

## Installation

Clone the repository:

```bash
git clone https://github.com/usman-30/Art-Generation-with-Neural-Style-Transfer.git
```

Navigate to the project directory:

```bash
cd Art-Generation-with-Neural-Style-Transfer
```

Install dependencies:

```bash
pip install tensorflow numpy matplotlib pillow scipy
```

Download the required pretrained VGG-19 model weights and place them in the `pretrained-model/` directory.

## Results

The project generates artistic images by combining image content with different artistic styles.

Generated outputs are available in the `output/` directory.

## Learning Outcomes

- Understanding convolutional neural networks.
- Understanding VGG-19 architecture.
- Learning content and style representations.
- Implementing Gram matrices.
- Understanding optimization and loss functions.
- Applying deep learning to image generation.

## Author

**Usman Ali**

BS Information Technology Graduate

GitHub: [usman-30](https://github.com/usman-30)

## Acknowledgements

This project was completed as part of a Deep Learning practical assignment.
git add README.md