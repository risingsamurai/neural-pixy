# neural-pixy

commit for working on regression


Idea

Building a neural network model that can detect plant diseases from leaf images. Farmers or users can upload a photo of a crop leaf and the model predicts whether it's healthy or diseased, and if diseased, which disease it is.

Plan
Use the PlantVillage dataset (has thousands of labeled leaf images across multiple crops like tomato, potato, corn etc)
Preprocess images — resize, normalize, augment (rotation, flip, brightness) to handle limited data and improve generalization
Build/train a CNN from scratch first as baseline, then try transfer learning with a pretrained model like MobileNetV2 or EfficientNet for better accuracy
Split data into train/val/test, track accuracy and loss curves, use confusion matrix to see which classes are getting misclassified
Once model performs well, wrap it in a simple frontend (Streamlit or basic web app) where user uploads an image and gets prediction + disease name
Optionally add a small info card for each disease (symptoms, basic treatment/prevention tips) to make it more useful, not just a classifier
Tech Stack
Python, TensorFlow/Keras or PyTorch
OpenCV for image preprocessing
Streamlit/Flask for the demo interface
Matplotlib/Seaborn for visualizing training results
Stretch Goals
Deploy as a mobile-friendly web app
Add Grad-CAM visualization to show which part of the leaf the model is focusing on (explainability)
Expand to more crop types if time permits
