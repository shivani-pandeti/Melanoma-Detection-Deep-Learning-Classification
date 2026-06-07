# Melanoma_Detection

## 🔬 Overview
A deep learning system for early detection of melanoma in dermoscopic images, developed by the NEXIS Student Technology Lab - Healthcare AI team. This project leverages state-of-the-art convolutional neural networks to distinguish between benign and malignant skin lesions, potentially expanding access to early skin cancer screening in primary care settings, college campuses, and underserved communities.

## ⚕️ Problem Statement
Melanoma is one of the most dangerous forms of skin cancer that spreads quickly but is highly treatable when caught early. The challenges in detection include:
- Subtle visual differences between melanoma and benign lesions
- Rarity of melanoma cases leading to class imbalance
- Image characteristic variations across clinics, devices, lighting, and skin tones
- Need for expert dermatological assessment

## 🎯 Objectives
- Develop an accurate deep learning model for melanoma classification
- Handle severe class imbalance (only 17.85% melanoma cases)
- Create a system suitable for teledermatology applications
- Improve accessibility to skin cancer screening

## 📊 Dataset
**ISIC 2019 Dataset**
- Focus on MEL (melanoma) label classification
- Binary classification: Melanoma vs Benign
- Strong class imbalance with benign lesions appearing far more frequently
- Images from various dermoscopic devices and clinical settings
- Training_Input Data can't be uploaded to Github as of file constraints (work was done in Azure AI Studio Instance)

### Dataset Statistics
| Class | Count | Percentage |
|-------|-------|------------|
| Benign (NV, BCC, BKL, AK, SCC, VASC, DF, UNK) | 10,875 | 82.15% |
| Melanoma (MEL) | 2,624 | 17.85% |

## 🛠️ Methodology

### Data Preparation
- Images resized to 224×224 pixels
- Normalization applied
- Stratified train-validation split to preserve class distribution

### Data Augmentation
To improve model generalization and simulate real-world variation:
- Random rotations
- Horizontal/vertical flips
- Shifts and zoom
- Brightness adjustments

### Models Evaluated
1. **EfficientNet-B0** (Best performing)
2. **ResNet-50**
3. **DenseNet-121**
4. **Custom CNN** (Baseline)

All models utilized:
- ImageNet pretrained weights
- Binary cross-entropy loss with class weighting
- Class weights to penalize melanoma misclassification


## 📈 Results

### Model Performance Comparison

| Model | Validation Accuracy | ROC-AUC | Strength |
|-------|-------------------|---------|-----------|
| **EfficientNet-B0** | ~83% | ~0.82 | Best overall balance |
| **ResNet-50** | ~84% | ~0.88 | Strong feature extraction |
| **DenseNet-121** | ~75% | ~0.85-0.90 | Deepest connections |
| **Custom CNN** | ~72% | ~0.65-0.80 | Lightweight baseline |

### Key Metrics
- **Primary Metric**: AUC-ROC for handling class imbalance
- **Clinical Metric**: Sensitivity at 95% specificity
- **Validation Accuracy**: Secondary metric for overall performance

## 🔮 Future Implications

### Immediate Goals
- Training on multi-institutional datasets for better generalizability
- Improved handling of darker skin tones to reduce bias
- Incorporating lesion segmentation to refine prediction accuracy
- Extending the system into teledermatology environments

### Long-term Vision
- Integration with student health services on college campuses
- Deployment in primary care settings
- Mobile application for at-home screening
- Real-time analysis during clinical examinations

### Potential Impact
As these systems scale, they may support:
- Earlier detection in underserved communities
- Reduced dermatology wait times
- Improved health outcomes nationwide
- Democratized access to specialist-level screening

## ⚠️ Limitations & Ethical Considerations
- Model should **not** replace professional medical diagnosis
- Performance may vary across different skin tones
- Requires continuous validation with diverse populations
- False negatives could delay critical treatment
- False positives may cause unnecessary anxiety

## 📊 Evaluation Metrics
```python
# Key metrics tracked
metrics = {
    'accuracy': 'Overall correct predictions',
    'auc_roc': 'Area under ROC curve',
    'sensitivity': 'True positive rate',
    'specificity': 'True negative rate',
    'precision': 'Positive predictive value'
}
```

## 📚 References
- ISIC 2019 Challenge Dataset
- EfficientNet: Rethinking Model Scaling for CNNs
- Deep Learning in Dermatology: A Review

## ⚕️ Medical Disclaimer
This tool is for research purposes only and should not be used as a substitute for professional medical advice, diagnosis, or treatment. Always consult with qualified healthcare providers for medical concerns.