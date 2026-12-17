# AI Dental Health Screening & Awareness Assistant (Singapore)

**Course:** IT2226 AI Innovator and Deep Learning Project — Year 2, School of Information Technology, Nanyang Polytechnic  
**Industry Context:** Inspired by the NYP x Oral Link Pte Ltd collaboration on AI oral-health screening

## 1. Project Overview

Dental disease in Singapore is widespread, often painless in its early stages, and costly when left untreated. This project combines a lightweight **Convolutional Neural Network (CNN)**, **Grad-CAM visual localization**, and an **open-source LLM (DeepSeek)** to bridge four key patient gaps:

1. **Detection Gap:** Screens user-uploaded oral photos across 6 dental classes and visually circles potential areas of concern without requiring costly manual bounding-box annotations.
2. **Understanding Gap:** Translates screening outputs into plain-language explanations of potential causes, progression, and urgency.
3. **Cost Gap:** Integrates Singapore MOH dental fee benchmarks, CHAS dental subsidy tiers, and Flexi-MediSave rules to provide non-binding out-of-pocket estimates.
4. **Action Gap:** Connects findings to actionable next steps, including nearby CHAS clinic discovery and appropriate home-care guidance.

---

## 2. System Workflow

```text
[ User Uploads Oral Photo ]
            |
            v
[ MobileNetV3-Small CNN ] ---> Predicts 1 of 6 classes + Confidence Score
            |
            +---> If "Normal": Displays clean original image & healthy summary
            |
            +---> If Issue Detected:
                        |
                        v
            [ Grad-CAM Localization ] ---> Generates heatmap & circles issue area
                        |
                        v
            [ DeepSeek LLM Payload ]  ---> Plain-language report, MOH/CHAS cost
                                           estimates, & clinic/home-care actions
```

---

## 3. Dataset Information

The supervised learning model is trained on the **Kaggle Oral Image Dataset** (`jhirshaikh/oral-image-dataset`, CC0 Public Domain), containing 4,375 images across 6 classes:

| Class | Image Count | Share of Dataset |
| :--- | :---: | :---: |
| **Calculus** | 1,296 | 29.6% |
| **Hypodontia** | 1,251 | 28.6% |
| **Tooth Discoloration** | 1,058 | 24.2% |
| **Normal** | 286 | 6.5% |
| **Mouth Ulcer** | 265 | 6.1% |
| **Caries** | 219 | 5.0% |

> **Note on Class Imbalance & Limitations:** Three classes account for 82% of the dataset, while *Caries* makes up only 5%. To prevent the model from ignoring minority classes, inverse-frequency **class weights** are applied in `nn.CrossEntropyLoss`. Additionally, gum disease (periodontitis/gingivitis) is not a labelled class in this dataset and is addressed through educational disclaimers in the reporting layer.

---

## 4. Tech Stack

* **Deep Learning Framework:** PyTorch & Torchvision (`MobileNetV3-Small` transfer learning)
* **Explainability & Localization:** `pytorch-grad-cam` (Grad-CAM) & OpenCV (`cv2`)
* **Compute Environment:** Google Colab (Free NVIDIA T4 GPU)
* **Data Processing & Visualization:** NumPy, Pillow (`PIL`), Matplotlib
* **Report Generation (Integration Layer):** DeepSeek LLM (API or local via Ollama)

---

## 5. How to Run the Code

This pipeline is optimized to run on **Google Colab** at zero cost.

### Step 1: Configure Runtime & Install Dependencies
1. Open the model notebook in [Google Colab](https://colab.research.google.com/).
2. Enable GPU acceleration: **Runtime -> Change runtime type -> T4 GPU**.
3. Install the Grad-CAM library in the first cell:
   ```bash
   !pip install grad-cam
   ```

### Step 2: Download the Dataset via Kaggle API
1. Go to your Kaggle Account Settings and click **Create New Token** to download `kaggle.json`.
2. Run the dataset download cell and upload `kaggle.json` when prompted:
   ```bash
   !kaggle datasets download -d jhirshaikh/oral-image-dataset
   !unzip -q oral-image-dataset.zip -d dataset
   ```
3. The data loader automatically detects nested folders inside `./dataset` and verifies that all 6 class folders are loaded.

### Step 3: Data Preprocessing & Model Initialization
* Images are resized to $224 \times 224$ pixels and normalized using ImageNet statistics.
* **Training Augmentations:** Random horizontal flip, random rotation ($\pm 15^\circ$), and brightness/contrast color jitter to simulate varying smartphone lighting conditions.
* **Data Split:** 80% Training / 20% Validation.
* **Architecture:** Pre-trained `MobileNetV3-Small` with frozen feature extraction layers and a custom 6-class linear classifier head.

### Step 4: Training & Checkpoint Fail-Safe
* Run the training loop (default: 10 epochs, Adam optimizer, learning rate $lr = 0.001$, class-weighted `CrossEntropyLoss`).
* **Auto-Checkpointing:** At the end of every epoch, the model weights, optimizer state, epoch count, and loss are saved to `latest_checkpoint.pth`.
* **Resuming Interrupted Training:** If Colab disconnects mid-training, re-run Steps 1–3 and execute the checkpoint reload cell to automatically detect `latest_checkpoint.pth` and resume from the last completed epoch.
* Once complete, the final model weights are saved as `dental_cnn_model.pth`.

### Step 5: Inference & Grad-CAM Visualization
1. Run the interactive upload cell (`files.upload()`) and select any dental photo from your local device.
2. The model predicts the class and softmax confidence score:
   * If **`Normal`** is predicted, the script displays the original image with a healthy status message.
   * If a **dental condition** is predicted, the script unfreezes parameters for gradient computation, runs Grad-CAM on the final convolutional block (`model.features[-1]`), thresholds activations $> 0.7$, and uses OpenCV contour detection (`cv2.minEnclosingCircle`) to circle the affected area.
3. The output displays a 3-panel visual comparison (**Original Image**, **AI Heatmap**, and **Located Issue**) alongside the structured prediction text ready for the DeepSeek LLM prompt.

---

## 6. Team Work Distribution

Based on the supervised learning pipeline architecture, contributions across the 4 team members are divided as follows:

| Team Member | Role / Phase | Key Contributions |
| :--- | :--- | :--- |
| Ngai Xin Yi | **Foundation**<br>Core Pipeline Architecture | • Designed and implemented the end-to-end PyTorch training and validation workflow.<br>• Initialized the pre-trained `MobileNetV3-Small` transfer learning architecture and custom 6-class head.<br>• Configured GPU acceleration (`cuda`) and tensor routing across training and inference loops. |
|  | **Preprocessing**<br>Data Engineering | • Built the automated Kaggle dataset download, extraction, and nested subfolder resolution logic.<br>• Engineered clinical-safe image augmentation and ImageNet normalization pipelines.<br>• Implemented dynamic class-weight calculation to counter severe class imbalance across the 6 conditions. |
|  | **Integration**<br>Localization & UX | • Implemented Grad-CAM visual mapping targeting the final convolutional layer (including parameter unfreezing for gradient flow).<br>• Built OpenCV heatmap thresholding and automated enclosing-circle detection.<br>• Designed conditional Normal vs. Issue user display logic and structured prediction payloads for the DeepSeek LLM. |
|  | **Optimization**<br>Model Accuracy | • Fine-tuned training hyperparameters (learning rate, batch size, epoch schedules) to maximize validation accuracy and minority-class recall.<br>• Evaluated model performance metrics and confusion patterns across all 6 classes.<br>• Implemented epoch-level model checkpointing (`latest_checkpoint.pth`) and crash-recovery fail-safes. |

---

## 7. Repository Structure

```text
├── notebooks/
│   └── dental_cnn_pipeline.ipynb   # Full Colab notebook (data, training, Grad-CAM, inference)
├── models/
│   ├── dental_cnn_model.pth        # Saved final trained model weights
│   └── latest_checkpoint.pth       # Auto-saved training checkpoint for crash recovery
├── slides/
│   └── team_contributions.html     # 4-slide team work distribution deck
└── README.md                       # Project documentation & setup guide
```

---

## 8. Safety, Ethics & Responsible AI Boundaries

In strict compliance with IT2226 project requirements and Singapore healthcare standards:

* **Non-Diagnostic Aid:** This tool is strictly for **preliminary screening and patient education**. It does **not** provide medical diagnoses or recommend prescription medication.
* **Emergency Escalation:** Users experiencing severe symptoms (e.g., facial swelling, uncontrolled bleeding, or dental trauma) must be immediately directed to call **995** or visit the nearest **A&E**.
* **Non-Binding Financial Estimates:** All treatment fees and subsidy calculations cite official MOH, CHAS, and CPF benchmarks and are presented as non-binding estimates subject to clinical assessment.
* **Privacy (PDPA):** User-uploaded oral images and profile details must be processed in accordance with Singapore's **Personal Data Protection Act (PDPA)**, minimizing data retention and obtaining explicit user consent.

---

## 9. References & Data Sources

* **Dataset:** [Kaggle Oral Image Dataset (`jhirshaikh`)](https://www.kaggle.com/datasets/jhirshaikh/oral-image-dataset)
* **Fee Benchmarks:** Ministry of Health (MOH) Dental Fee Benchmarks & Public Healthcare Average Fees
* **Subsidies:** Community Health Assist Scheme (CHAS) Dental Subsidy Guidelines & Clinic Locator
* **Financing:** CPF Board — MediSave & Flexi-MediSave Rules for Dental Procedures
* **Health Education:** Health Promotion Board (HPB) & National Dental Centre Singapore (NDCS)

# Hi this is the chatbot side
