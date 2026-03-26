How to Run
Step 1 — Install Requirements
pip install numpy opencv-python matplotlib pillow
Step 2 — Run Encryption
python acfm_encrypt.py

The program will:

Prompt user to select a medical image
Perform ACFM encryption
Save encrypted image
Generate integrity hash

Output:

Encrypted Image: ACFM_Encrypted.png
Hash: XXXXXXXX
Step 3 — Run Decryption
python acfm_decrypt.py

User inputs:

encrypted image
integrity hash

Output:

Decrypted Image: ACFM_Decrypted.png
Integrity Verified: TRUE
Input Format

The framework accepts:

PNG images
JPG images
BMP images
TIFF medical images
grayscale or RGB

Example:

input/
 ├── retina.png
 ├── skin.jpg
 └── lung_ct.png

Image is automatically converted into:

P ∈ Z256^(H × W × D)
Output Format

Encryption output:

C ∈ Z256^(H × W)

Saved as:

ACFM_Encrypted.png

Decryption output:

P_reconstructed ∈ Z256^(H × W × D)

Saved as:

ACFM_Decrypted.png
Dataset Usage

To evaluate the performance of the proposed medical-image encryption framework, three publicly available datasets were used representing different medical imaging modalities.

1. Diabetic Retinopathy Detection Dataset

Source
https://www.kaggle.com/competitions/diabetic-retinopathy-detection

This dataset originates from the EyePACS diabetic retinopathy screening program and contains high-resolution retinal fundus images captured under real-world clinical conditions using multiple imaging devices. Each image corresponds to a patient eye examination and is graded by trained clinicians according to a standardized diabetic retinopathy severity scale:

0 — No DR
1 — Mild
2 — Moderate
3 — Severe
4 — Proliferative DR

These clinically annotated images provide benchmark data for evaluating encryption performance on retinal imaging modalities.

2. Skin Cancer Detection Dataset

Source
https://www.kaggle.com/datasets/jaiahuja/skin-cancer-detection

This dataset consists of 2357 dermoscopic skin lesion images compiled from the International Skin Imaging Collaboration (ISIC) archive. The dataset includes multiple disease categories:

Actinic keratosis
Basal cell carcinoma
Dermatofibroma
Melanoma
Nevus
Pigmented benign keratosis
Seborrheic keratosis
Squamous cell carcinoma
Vascular lesion

Images are grouped according to ISIC diagnostic classification. The dataset is released under CC0 Public Domain license and allows unrestricted academic use.

3. Lung Cancer Dataset (NLST)

Source
https://doi.org/10.7937/TCIA.HMQ8-J677

The lung cancer dataset is derived from the National Lung Screening Trial (NLST) available through The Cancer Imaging Archive (TCIA). It contains low-dose CT lung images collected from high-risk participants across multiple medical centers under standardized screening protocols.

The dataset includes:

Low-dose CT lung scans
Radiological screening images
Clinical metadata
curated annotations

Standardized imaging procedures and centralized data management ensure annotation consistency and quality control.

Dataset Processing
Datasets are used without modification
No additional annotation performed
Each dataset processed independently
No overlap between datasets
No training or classification performed
Only encryption evaluation conducted

The datasets are used solely to evaluate:

encryption performance
reconstruction fidelity
histogram uniformity
statistical security metrics
Repository Structure
ACFM/
│
├── acfm_encrypt.py
├── acfm_decrypt.py
├── pseudo_random.py
├── substitution.py
├── diffusion.py
├── scrambling.py
│
├── input/
├── output/
│
└── README.md
Reproducibility

All experiments were executed using:

Python 3.9
NumPy
OpenCV
Ubuntu 20.04
Intel i9 CPU
32 GB RAM

Encryption rounds:

R = 30 to 200

Key length:

256-bit equivalent entropy
Citation

If you use this code, please cite:

Adaptive Cryptographic Fusion Model (ACFM) for Efficient and Secure Medical-Image Encryption

License

This code is provided for academic and research purposes only.