#  <p align="center">Multimodal Emotion and Depression Co-detection Method Based on Source-Free Domain Adaptation and Task Specialization</p>

 <p align="center">Jia Liu, Yiyang Wang, Tianshuo Fu, Yangrui Zhang, and Dapeng Chen*</p>
  <p align="center">Nanjing University of Information Science & Technology</p>

---
## <p align="center">ABSTRACT</p>
Recognizing emotional states and detecting depression play a critical role in psychiatric healthcare. However, current methodologies are frequently hindered by limited data availability, high inter-subject variance, and inadequate integration of diverse modalities. Furthermore, prior research frequently addresses these dual objectives separately. To overcome these limitations, this study introduces a cooperative detection network for multimodal emotion and depression, driven by task specialization and source-free domain adaptation (SFDA). A key feature of this architecture is its capacity to support cross-individual generalization for both tasks without access to source domain datasets during target adaptation. The two tasks have separate predictors. Methodologically, our approach relies on acoustic features and electroencephalography (EEG) recordings as the core inputs, supplemented by textual data integration. During source training, Contrastive EEG-Audio-Text Learning (CEAT) projects the heterogeneous data streams into a common feature dimension, thereby facilitating semantic alignment across modalities. Moreover, we incorporate a tailored SFDA protocol. The protocol combines a freeze-thaw mechanism, knowledge distillation, and most-likely category encouragement to adapt the target predictor using a fixed source predictor and cached predictions on unlabeled target inputs. Performance evaluations reveal that our model attains 93.17% accuracy and 92.32% precision on the MODMA benchmark for depression screening. For cross-subject emotion classification, accuracy reaches 87.79% on SEED and 62.11% on SEED-IV. The SEED-IV result is below the 63.69% achieved by DCENet but above most reported baseline accuracies.

## <p align="center">Method Overview</p>
![Architecture](assets/图1.jpg)

Feature Extractors
![Architecture](assets/图2.jpg)

Task-specific SFDA
![Architecture](assets/图3.jpg)



# CEAT + SFDA  Skeleton

This repo provides a runnable skeleton for:
- Multimodal encoders (EEG/Audio/Text)
- CEAT-style contrastive alignment (E-A, E-T, A-T)
- Source training (supervised)
- Target SFDA adaptation 
- Evaluation

## Quick start
```bash
pip install -r requirements.txt


python scripts/_debug_data.py

python scripts/_debug_model.py

python scripts/train_source.py --data_cfg configs/seed.yaml --model_cfg configs/model.yaml

python scripts/adapt_target_sfda.py --data_cfg configs/seed.yaml --model_cfg configs/model.yaml --sfda_cfg configs/sfda.yaml \
  --source_ckpt runs/seed_emotion/source_best.pt

python scripts/evaluate.py --data_cfg configs/seed.yaml --model_cfg configs/model.yaml --ckpt runs/seed_emotion/source_best.pt
