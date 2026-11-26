# TeraScan AI

### Potato Disease Detection Using Artificial Intelligence

TeraScan AI is an AI-based application that helps farmers identify potato plant diseases using images of plant leaves. By taking or uploading a picture, users can get a prediction of the plant's condition using a Deep Learning model.

Plant diseases are one of the major challenges in agriculture, causing reduced crop productivity and financial losses for farmers. This project aims to make disease detection easier, faster, and more accessible through Artificial Intelligence.

## About the Project

The application uses a Convolutional Neural Network (CNN) trained to classify potato leaves into different categories. Users can upload an image of a leaf, and the model analyzes it to predict its condition.

Currently, the model supports three classes:

- Healthy
- Early Blight
- Late Blight

Additional plant diseases will be introduced in future versions.

## Features

- Image-based potato disease detection
- Deep Learning-based image classification
- Mobile application for easy access
- FastAPI backend for model inference
- Model optimization using quantization
- Cloud deployment using Google Cloud Platform

## Technologies Used

| Technology | Purpose |
|---|---|
| Python | AI model development |
| TensorFlow / Keras | Model training and inference |
| CNN | Image classification |
| Quantization | Model optimization |
| FastAPI | Backend API |
| React Native | Mobile application |
| Google Cloud Platform | Model deployment |

## Model

The model was trained using a potato leaf image dataset and uses a Convolutional Neural Network to learn patterns associated with different plant conditions.

The model is designed to classify images into Healthy, Early Blight, and Late Blight categories.

## Dataset

The training images were obtained from the PlantVillage dataset.

[PlantVillage Dataset – Kaggle](https://www.kaggle.com/datasets/arjuntejaswi/plant-village)

## UI Design

The web application interface was designed using Figma.

<p align="center">
  <img src="./Figma_potato_disease_predictor.png" width="85%" alt="TeraScan AI application design"/>
</p>

## Deployment

The trained model is deployed on Google Cloud Platform (GCP), and FastAPI is used to provide an API through which the mobile application communicates with the model.

## Future Improvements

- Support more plant diseases and crops.
- Improve model accuracy and reliability.
- Optimize model performance for mobile and low-resource environments.
- Provide more information about detected diseases and possible prevention methods.

## Developer

**NIYOMUGABO Etiene**

AI, Machine Learning, Deep Learning, and Software Development Enthusiast.

TeraScan AI is developed by NIYOMUGABO Etiene in collaboration with Code Explorer Rwanda Ltd.

## Acknowledgements

Special thanks to the PlantVillage dataset contributors for providing the images used in training this model.

---

**Built with passion, coffee, and code.**

