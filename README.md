# ♻️ EcoSort AI – Waste Recognition & Recycling Guide

An AI system that identifies waste from a photo and gives recycling guidance.

- **Model:** CNN (MobileNetV2, transfer learning + fine-tuning)
- **Classes:** Plastic, Paper, Cardboard, Glass, Metal, Organic
- **Dataset:** Kaggle Garbage Classification (6,571 images)
- **Test accuracy:** 91.48% | **Macro F1:** 0.912
- **Tech:** Python, TensorFlow/Keras, OpenCV, Streamlit

## Run locally
```
pip install -r requirements.txt
streamlit run app.py
```

## Team
Shuvro Das (241-115-135) · Manosh Paul (241-115-106)
