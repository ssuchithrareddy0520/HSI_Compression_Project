# Hyperspectral Image Compression Project
    
## 📖 Project Title
**Adaptive Channel Filtering Framework for High-Efficiency Hyperspectral Image Compression**
---

## 📖 Abstract
Modern remote sensing satellites capture **hyperspectral images (HSIs)** with hundreds of spectral bands per pixel. While these images provide detailed information for environmental monitoring, agriculture, defense, and scientific applications, they also generate **massive datasets** that are challenging to store and transmit.  

Traditional compression methods (e.g., JPEG2000, SPIHT) achieve efficient compression but often lose **critical spectral details**, especially at high compression ratios. Recent deep learning-based methods improve accuracy but introduce **heavy computational and storage overhead**, making them less practical for real-world deployment.  

This project proposes an **Adaptive Channel Filtering (ACF) Framework** for high-efficiency HSI compression. The framework applies a standard lossy codec (such as JPEG2000 or HEVC) to compress the HSI, followed by **Least Squares Regression (LSR)-based channel filtering**. The learned filters (β\*) capture inter-channel correlations and are transmitted as lightweight side information. At the decoder, the filters adaptively refine the reconstructed image, effectively reducing compression artifacts and improving quality with negligible overhead.  

---

## ⚙️ Requirements
- Python 3.8+
- NumPy
- OpenCV
- scikit-learn
- glymur (for JPEG2000 support)
- fpzip (for lossless side-information compression)
- Matplotlib (for visualization)

Install all dependencies:
```bash
pip install -r requirements.txt

### Base Codecs
See Codecs.py for HEVC and VVC, etc.

## Encode
```bash
python encode.py -i data/ARAD/ARAD_1K_0901.tif -codec JPEG2000 -Q 6
```

## Decode
```bash
python decode.py -i outputs/ARAD_1K_0901_JPEG2000_s1.0_Q6.0_D0_prec32/ARAD_1K_0901.bin -org data/ARAD/ARAD_1K_0901.tif
```


