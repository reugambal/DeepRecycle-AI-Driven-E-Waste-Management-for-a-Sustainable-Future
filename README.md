DeepRecycle: AI-Powered E-Waste Classifier
Project Overview

DeepRecycle is an AI-driven project designed to automatically classify electronic waste (e-waste) into five categories:

Battery

Circuit Board

Metal

Plastic

Mobile

Using deep learning models (CNN, ResNet, VGG16), this system improves recycling efficiency, reduces human exposure to hazardous materials, and promotes sustainable environmental practices.

Features

Automatic Classification: Upload an image of e-waste and get instant predictions.

Web Interface: Built with Streamlit, accessible via browser.

Supports Multiple Formats: Accepts .jpg and .png images.

Lightweight and Efficient: CNN-based model ensures fast predictions.

How It Works

Upload an e-waste image via the web interface.

Preprocessing: Resizes to 100x100 pixels and normalizes.

Prediction: Deep learning model predicts the category.

Display Results: Shows the uploaded image and predicted class.

Installation

Clone the repository:

git clone https://github.com/yourusername/DeepRecycle.git
cd DeepRecycle


Install dependencies:

pip install -r requirements.txt


Run the app locally:

streamlit run app.py


Or use Google Colab with ngrok for a public URL.

Dataset

The model is trained on simulated and real e-waste images, evenly distributed across 5 classes.

Images include batteries, circuit boards, metal, plastic, and mobile phones.

Technologies Used

Python, TensorFlow/Keras, Streamlit

Convolutional Neural Networks (CNN)

Google Colab (optional for cloud execution)

Usage

Open the web app in browser (ngrok URL if using Colab).

Upload an image of e-waste.

View predicted class instantly.

Future Improvements

Expand to more e-waste categories.

Integrate object detection to classify multiple items in one image.

Deploy as a full web platform with database storage.

License

MIT License
