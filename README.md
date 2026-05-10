# Prodigy InfoTech Task-05: Neural Style Transfer (NST) 
[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/drive/1wdzTJw8gc8NCGPiN1kt40sdzZVyrpr-F?usp=sharing)


This project is part of my internship at **ProDigy InfoTech**. It demonstrates the application of **Convolutional Neural Networks (CNN)** to perform Neural Style Transfer, blending the structural content of one image with the artistic style of another.

## 🚀 Live Demo
You can interact with this project directly here:  
**https://mahalakshmiv088-prodigy-task5.hf.space**

---

## 📖 Project Overview
Neural Style Transfer is an optimization technique used to take two images—a **content image** and a **style reference image** (such as an artwork by a famous painter)—and blend them together so the output image looks like the content image, but “painted” in the style of the style reference image.

### Key Features:
* **Pre-trained VGG19:** Uses the VGG19 architecture (trained on ImageNet) as a feature extractor.
* **Gram Matrix Logic:** Calculates the style loss by computing the correlation between different filter responses.
* **Gradio Interface:** A user-friendly UI for uploading images and viewing results in real-time.

---

## 🛠️ How It Works
The model works by defining two separate loss functions:
1. **Content Loss:** Ensures the generated image preserves the shapes and objects of the original photo (extracted from higher-level layers like `block5_conv2`).
2. **Style Loss:** Uses the **Gram Matrix** to capture the textures and patterns of the artwork (extracted from multiple lower-level layers).



---

## ⚙️ Installation & Local Setup

To run this project locally, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone [https://huggingface.co/spaces/YOUR_USERNAME/YOUR_SPACE_NAME](https://huggingface.co/spaces/YOUR_USERNAME/YOUR_SPACE_NAME)
   cd YOUR_SPACE_NAME
