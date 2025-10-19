# Machine Learning Portfolio - Jupyter Notebooks

A collection of professionally crafted Jupyter notebooks demonstrating various machine learning techniques and deep learning applications.

## 📚 Notebooks Overview

### 🧠 Deep Learning
- **[CNN Hyperparameter Optimization](fashion_mnist_cnn_hyperparameters.ipynb)** - Exploring hyperparameters in Convolutional Neural Networks using Fashion MNIST dataset
- **[Generative Adversarial Networks](gan_celeba_faces.ipynb)** - DCGAN implementation for realistic face generation using CelebA dataset  
- **[Recurrent Neural Networks](rnn_time_series_prediction.ipynb)** - LSTM networks for time series prediction on both synthetic and real financial data

### 🔍 Machine Learning
- **[Sentiment Classification](sentiment_classification.ipynb)** - Natural Language Processing with TF-IDF vectorization and logistic regression
- **[K-Means Text Clustering](kmeans_text_clustering.ipynb)** - Unsupervised learning with sentence embeddings for text clustering

## 🛠️ Technologies Used

- **Deep Learning**: TensorFlow/Keras, CNN, GAN, LSTM
- **Machine Learning**: Scikit-learn, TF-IDF, K-Means, Logistic Regression
- **NLP**: Sentence Transformers, Text Classification, Clustering
- **Data Processing**: NumPy, Pandas, Matplotlib
- **External APIs**: Yahoo Finance (yfinance)

## 🎯 Key Features

- **Professional Code Quality**: Clean, well-documented implementations
- **Real-World Applications**: Financial data analysis, computer vision, NLP
- **Educational Value**: Step-by-step explanations and methodology
- **Reproducible Results**: Complete workflows from data loading to evaluation

## 📊 Notebook Highlights

### Fashion MNIST CNN
- Hyperparameter optimization (Adam vs RMSprop, Dropout rates)
- Achieved 91% validation accuracy
- Comprehensive architecture analysis

### CelebA GAN
- Deep Convolutional GAN (DCGAN) implementation
- Generator and Discriminator architecture
- Real vs. fake image comparison

### Time Series LSTM
- Sliding window approach for sequence prediction
- Both synthetic (sine wave) and real data (Apple stock) examples
- Proper train/validation/test splits for time series

### Sentiment Analysis
- 100 English sentences dataset (50 positive, 50 negative)
- TF-IDF feature extraction
- Model interpretability with feature importance

### Text Clustering
- Sentence transformer embeddings
- PCA visualization of high-dimensional text data
- Practical applications in document organization

## 🚀 Getting Started

1. Clone this repository
2. Install required dependencies:
   ```bash
   pip install tensorflow scikit-learn sentence-transformers yfinance matplotlib pandas numpy
   ```
3. Open any notebook in Jupyter Lab or Google Colab
4. Run cells sequentially to reproduce results

## 📈 Results Summary

- **CNN**: 91% accuracy on Fashion MNIST with optimized hyperparameters
- **GAN**: Successful generation of realistic face images from noise
- **LSTM**: Effective time series prediction on financial data
- **Sentiment**: High accuracy text classification with TF-IDF
- **Clustering**: Meaningful text groupings using embeddings

## 🎓 Educational Value

These notebooks serve as:
- **Portfolio demonstrations** of ML/DL skills
- **Learning resources** for ML practitioners
- **Code examples** for common ML tasks
- **Best practices** in notebook organization and documentation

---

*Created for educational and portfolio purposes. All implementations follow industry best practices and include comprehensive documentation.*