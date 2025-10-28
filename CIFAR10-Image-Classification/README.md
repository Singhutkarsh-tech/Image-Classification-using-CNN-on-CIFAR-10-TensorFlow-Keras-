Image Classification on CIFAR-10 using CNN (TensorFlow/Keras)

This project implements and compares two custom CNN architectures on the CIFAR-10 dataset using TensorFlow/Keras. It demonstrates progression from a baseline model to an optimized architecture with data augmentation, batch normalization, and global average pooling—achieving a significant performance boost

Objective:

To build an end-to-end image classification pipeline on CIFAR-10, starting from exploratory analysis to training, regularization, optimization, evaluation, and inference—without using transfer learning or pretrained weights.

Final Results (Test Set)

Model Version	Description	Accuracy	Loss
V1	Baseline CNN	73.55%	0.8015
V2	Augmentation + BatchNorm + GAP	84.99%	0.5229

V2 achieves +11.4% absolute improvement over the baseline

├── models/
│   ├── best_cifar_cnn.keras        # Baseline checkpoint
│   └── best_cifar_cnn_v2.keras     # Optimized model
├── 01_eda.ipynb                    # Dataset exploration
├── 02_train_cnn.ipynb              # Model V1 training
├── 02_train_cnn_v2.ipynb           # Model V2 training
├── eval_infer.ipynb                # Evaluation & inference



 Exploratory Analysis Highlights (01_eda.ipynb)
	•	Dataset: 60,000 images (32×32 RGB), evenly distributed across 10 classes.
	•	Normalized all inputs to [0,1].
	•	Visual inspection confirms clean and well-structured data.
	•	Pixel distribution and class balance validate the dataset’s suitability for CNN training.


- Baseline Model (V1 – 02_train_cnn.ipynb)

Key Features
	•	Two Conv–BatchNorm–MaxPool blocks
	•	Dense classifier with Dropout
	•	Trained without augmentation

Performance
	•	Test Accuracy: 73.5%
	•	Observed slight overfitting after ~15 epochs


- Optimized Model (V2 – 02_train_cnn_v2.ipynb)

Enhancements
	•	Real-time data augmentation:
	•	Random contrast
	•	Horizontal flips
	•	Zero padding + Random cropping (improves spatial robustness)
	•	Increased model capacity: deeper Conv layers (64→128→256 filters)
	•	Batch Normalization across all convolutional blocks
	•	GlobalAveragePooling2D to reduce parameters and overfitting
	•	Adaptive learning rate scheduling via ReduceLROnPlateau

- Outcome
	•	Test Accuracy: 84.99%
	•	Stable validation curve and better generalization

- Inference & Error Analysis (eval_infer.ipynb)
	•	Loaded best-performing checkpoints
	•	Generated predictions and classification reports
	•	Visualized correct vs misclassified samples
	•	Identified classes with highest misclassification overlap (e.g., cat vs dog, deer vs horse)


This project represents a foundational deep learning workflow built from scratch. It sets the groundwork for transition into advanced architectures, transfer learning, and upcoming work in LLMs, Vector Databases, and Retrieval-Augmented Generation (RAG).

Utkarsh Singh
ML & Data Engineering Enthusiast | Transitioning into Advanced Deep Learning & RAG Systems