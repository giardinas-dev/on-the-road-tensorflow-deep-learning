# on-the-road-tensorflow-deep-learning


Deep Learning projects implemented with TensorFlow/Keras, focused on neural network models for real-world tasks. The repository contains:

[Animal Recognition for Self-Driving](https://colab.research.google.com/drive/19XydtB4gbYJGXP3Waxtvd3pJdbolzRb0#scrollTo=BBk0JD_I6XsT)
 – a deep learning project applying pre-trained convolutional neural networks (CNNs), including architectures like ResNet, for autonomous vehicle animal detection. Some layers of the pre-trained networks were fine-tuned on the training set, and an error analysis was performed to identify misclassifications and improve model performance. The project also explores using neural networks as feature extractors, where features from intermediate layers are extracted from images and then fed into classical models such as regression or KNN for comparison. Features include data preprocessing, augmentation, image transformations, tensor manipulation, handling outliers, visualization of intermediate and final results, evaluation across multiple performance metrics, and detailed reporting of outcomes.

The project emphasizes: preprocessing and cleaning of datasets, augmentation and balancing of image data, application of transformations and tensor operations, feature extraction via CNNs, fine-tuning of pre-trained layers, error analysis, benchmarking classical vs deep learning approaches, visualization of features and predictions, performance comparison across different models, and comprehensive reporting and analysis of results.

Technologies used: TensorFlow, Keras, pandas, numpy, matplotlib, seaborn, executed in Google Colab.
