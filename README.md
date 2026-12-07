# ARCHVIZ — Image-to-Image Translation using cGAN

An image-to-image translation project developed as part of the **Prodigy Infotech Generative AI Internship (Task 04)**.

## Project Overview

ARCHVIZ uses a Conditional Generative Adversarial Network (cGAN) based on the Pix2Pix architecture to transform coloured architectural label maps into building facade images.

The project uses a U-Net Generator and a PatchGAN Discriminator to learn the relationship between architectural layouts and corresponding real building photographs.

## Features

- Image-to-image translation using Pix2Pix
- U-Net based Generator
- PatchGAN Discriminator
- Adversarial and L1 loss functions
- Image comparison and visualization
- Interactive Gradio web interface

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Matplotlib
- PIL
- Gradio
- Google Colab

## Dataset

CMP Facades Dataset — paired architectural label maps and real building facade photographs.

## Project Structure

```text
PRODIGY_GA_04_Pix2Pix_Image_Translation/
│
├── PRODIGY_GA_04_Pix2Pix_Image_Translation.ipynb
├── final_comparison.png
├── README.md
└── requirements.txt
```

## How It Works

1. Load paired architectural label maps and building photographs.
2. Preprocess and normalize the images.
3. Train the U-Net Generator and PatchGAN Discriminator.
4. Generate facade images from architectural label maps.
5. Visualize the input and generated output.
6. Launch the ARCHVIZ interface using Gradio.

## Output

The model demonstrates architectural image translation. Generated images may contain visual imperfections due to the limitations of the training process.

## Application

The Gradio interface, **ARCHVIZ — The Architecture Lab**, allows users to upload architectural label maps and view generated facade predictions.

## Internship

**Organization:** Prodigy Infotech  
**Task:** GA-04 — Image-to-Image Translation with cGAN  
**Architecture:** Pix2Pix

---

*Developed as part of the Generative AI Internship.*
