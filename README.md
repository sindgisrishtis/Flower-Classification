**🌸 Flower Classification using CNN**
A deep learning project that classifies images of flowers into five categories using a Convolutional Neural Network (CNN).
The project includes dataset preprocessing, model training, and a Streamlit web interface for live predictions.

__🚀 Features__
🌼 Classifies 5 flower types: Daisy, Dandelion, Rose, Sunflower, Tulip
🧠 Trained using a custom CNN model
📊 Data preprocessing + augmentation for higher accuracy
🖥️ Interactive Streamlit app for uploading images
📈 ~92% model accuracy
🔍 Shows confidence score for each prediction
💾 Trained model saved as .h5

__🛠 Tech Stack__
Component	            Technology
Programming Language	Python
Deep Learning	        TensorFlow, Keras
Web App	                Streamlit
Data Handling	        NumPy, Pandas
Visualization	        Matplotlib
Image Processing	    Pillow

__🧠 How the Model Works__
1. Data Preprocessing
Resize images
Normalize pixel values
Apply augmentation (flip, rotate, zoom)
2. CNN Architecture
3 Convolution layers
MaxPooling layers
Dropout regularization
Fully connected dense layers
Softmax output (5 classes)
3. Training
ImageDataset from directories
Adam optimizer
SparseCategoricalCrossentropy loss
15 epochs

__📊 Results__
Accuracy: ~92%
Performs very well on all 5 flower species
Occasional misclassification on visually similar species
Robust due to augmentation and balanced dataset

__📝 Conclusion__
This project successfully demonstrates how CNNs can classify flower species with high accuracy.
It can be extended into real-world applications such as:
Smart Farming
Botanical research tools
Mobile flower-recognition apps
Educational tools

__🔮 Future Enhancements__
Add more flower species
Use transfer learning (VGG16, ResNet)
Deploy web app publicly
Add real-time camera detection
Integrate with IoT for farming automation

__🤝 Contributing__
Contributions are welcome!
Feel free to open issues or submit pull requests.

**📩 Contact**
Srishti S Sindgi 
📧 Email : sindgisrishti@gmail.com 
🔗 GitHub: https://github.com/sindgisrishtis

