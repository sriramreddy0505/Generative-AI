1. What is image classification?
Image classification is a computer vision technique that identifies what is present in an image.
 in classification ResNet50 stands for Residual Network with 50 layers.
It is a deep convolutional neural network (CNN) used for image recognition.
Its important features are:
- Extracts features from images.
- Identifies patterns, shapes and textures.
- Uses residual connections to help train deeper networks.
- Can classify images into 1,000 ImageNet categories when using pretrained weights.
   2. What is BLIP?
BOOTSTRAPPING LANGUAGE-IMAGE PRE-TRAINING
BLIP is an AI model that understands images and generates text descriptions.
Unlike image classification, which usually returns a category, BLIP can generate a sentence.
 How does BLIP work?
1. You provide an image.
2. BLIP processes the visual information.
3. It extracts important image features.
4. Its language-generation component produces a sentence.
5. You receive an automatic image caption.
   3. What is object detection?
Object detection identifies objects and their locations inside an image.
   Image classification                  	Object detection
Identifies image category             	   Identifies multiple objects
Usually gives one image-level prediction	 Gives object labels and locations
No bounding boxes                         	Uses bounding boxes
  4. What is Gradio?
Gradio is a Python library that helps you create a web interface for your machine learning models.
 Gradio provides:
- Image upload.
- Webcam image capture.
- Text input and output.
- Image output.
- Buttons.
- Interactive web applications.
We will use Gradio to connect all three AI models.
    5. Build the complete project in VS Code
   Step 1: Create project folder
  open windows cmd
  D:
mkdir image_ai_project
cd image_ai_project
python -m venv venv
venv\Scripts\activate
terminal is :
(venv) D:\image_ai_project>
Step 2: Install libraries
First, install PyTorch and Torchvision.
 python -m pip install torch torchvision
then install remaining libraries:
python -m pip install gradio transformers pillow
check installation:
python -c "import torch, torchvision, gradio, transformers; print('All libraries installed')"
requirement text:
torch
torchvision
gradio
transformers
pillow
