\# DACT-Net: Brain Tumor Classification



\## Project Overview



An intelligent deep learning framework for brain tumor classification using MRI images. The proposed Difficulty-Aware Adaptive CNN–Transformer Network (DACT-Net) integrates CNN-based feature extraction, Transformer-based contextual learning, adaptive feature fusion, and prototype-guided prediction.



\## Tumor Categories



\- Glioma

\- Meningioma

\- No Tumor

\- Pituitary Tumor



\## Key Features



\- EfficientNetB0-based feature extraction using transfer learning.

\- Lightweight Transformer branch for contextual feature extraction.

\- Input-dependent adaptive gating for CNN–Transformer feature fusion.

\- Prototype-guided prediction using Euclidean distance.

\- Gradient-based visual explanations for the baseline model.

\- Performance evaluation using accuracy, precision, recall, F1-score, and confusion matrix.



\## Technology Stack



\- Python

\- TensorFlow and Keras

\- NumPy

\- Pandas

\- Scikit-learn

\- Matplotlib

\- Google Colab



\## Dataset



The dataset consists of 10,560 brain MRI images across four categories.



\- Training: 70% (7,392 images)

\- Validation: 15% (1,584 images)

\- Testing: 15% (1,584 images)

\- Input image size: 224 × 224 × 3



\## Proposed Methodology



1\. MRI image preprocessing and augmentation.

2\. CNN feature extraction using EfficientNetB0.

3\. Contextual feature extraction using a lightweight Transformer.

4\. Adaptive CNN–Transformer feature fusion.

5\. Softmax-based classification.

6\. Prototype-guided prediction.

7\. Performance evaluation.



\## Experimental Results



| Model | Test Accuracy |

|---|---:|

| EfficientNetB0 Baseline | 90.78% |

| Static CNN–Transformer Fusion | 91.73% |

| Adaptive DACT-Net | 92.36% |

| DACT-Net + Prototype-Guided Prediction | 92.42% |



The final framework achieved a test accuracy of 92.42%, improving upon the baseline by 1.64 percentage points.



\## Prototype-Guided Prediction



Class prototypes are constructed by averaging the feature representations of training images belonging to each class. Euclidean distance is used to calculate similarity between a new image's features and the class prototypes.



Final Score = 0.7 × DACT-Net Prediction + 0.3 × Prototype Similarity Score



\## How to Run



1\. Clone or download this repository.

2\. Open the Jupyter notebook in Google Colab.

3\. Enable GPU acceleration.

4\. Configure the dataset and saved model paths.

5\. Install the required dependencies.

6\. Execute the relevant notebook cells in sequence.



The dataset and trained model files are not included in this repository. They must be obtained or generated separately.



\## Future Enhancements



\- External dataset validation.

\- Improved classification of visually similar tumor categories.

\- Enhanced model interpretability.

\- Further optimization of adaptive feature fusion.



\## Disclaimer



This project is developed for academic and research purposes and is not intended for clinical diagnosis.

