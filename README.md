# AIC354-ML-Assignment

**Course:** Machine Learning (AIC354)
**University:** COMSATS University Islamabad, Sahiwal Campus
**Submitted by:** Alishba
**Registration No:** SP24-BCS-129
**GitHub username:** ALISHBA572
**Repository link:** https://github.com/ALISHBA572/AIC354-ML-Assignment

## Repository contents
 File / Folder | Description 
 `README.md` | Introduction, summary and diagrams 
 [`ML_ Lab -Assignment_3(129).pdf`](<ML_ Lab -Assignment_3(129).pdf>) | Complete assignment report 
 `Images/Clustering.png` | K-Means, DBSCAN and dendrogram results 
 `Images/ANN-Backpropagation.png` | Neural network with forward and backward pass 

## Introduction to Clustering
Clustering is an **unsupervised learning** technique. It groups data points that are similar to each other without using any labels, so it helps to find hidden patterns in data.

- **K-Means:** K is chosen in advance and points are grouped around centres. The *elbow method* (WCSS vs K) is used to select K. Limitation: it is affected by outliers and works best for round clusters.
- **DBSCAN:** a density-based method. It uses *epsilon* (neighbourhood radius) and *MinPts* (minimum points). Points are divided into core, border and noise points. It finds clusters of any shape and does not need K.
- **Hierarchical clustering:** builds a tree called a *dendrogram*. Agglomerative is bottom-up (merge) and divisive is top-down (split). Single linkage uses the closest points and complete linkage uses the farthest points.

**Real-life uses:** customer segmentation, grouping complaint locations on a map, and grouping students by marks and attendance.

![Clustering](Images/Clustering.png)

## Introduction to Artificial Neural Networks (ANN)
An ANN has an input layer, one or more hidden layers and an output layer. Each connection has a **weight**, each neuron has a **bias**, and an **activation function** (sigmoid, ReLU) lets the network learn complex patterns.

**How a network learns (Backpropagation):**
1. **Forward propagation:** the input passes through the layers and gives a prediction.
2. **Loss function:** measures how far the prediction is from the real answer.
3. **Backward pass:** the error is sent backward and the **gradient** of every weight and bias is found using the chain rule.
4. **Gradient descent:** `new weight = old weight - learning rate x gradient`.
5. Repeat for many epochs until the loss becomes small.

The **learning rate** matters: if it is too high the loss jumps around and may never settle, and if it is too low the training becomes very slow.

![ANN and Backpropagation](Images/ANN-Backpropagation.png)

## Summary of what I learned
- Clustering finds groups in unlabeled data, and K-Means, DBSCAN and hierarchical clustering do it in different ways.
- The elbow method helps to choose K for K-Means.
- DBSCAN is better than K-Means when the data has noise or non-round shapes.
- A dendrogram helps to choose the number of groups after clustering.
- A neural network learns by predicting, calculating the loss, and then updating weights and biases with backpropagation and gradient descent.
- A good learning rate is important for stable training.

## Tools used
Python, NumPy, scikit-learn, SciPy, Matplotlib, Google Colab
