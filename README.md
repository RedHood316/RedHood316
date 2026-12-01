# Md Sami Ul Hoque

### Synthetic data · Computer vision · Embedded machine learning

I build labeled datasets and vision systems for problems where real training data are scarce. I am a **Computer Engineering PhD student and Graduate Research Assistant at UT Dallas**, in the Embedded Machine Learning Lab. I am seeking a **Summer 2027 internship** in synthetic data, computer vision or embedded AI.

[Research website](https://icmarkingsynthetic.github.io/) · [Dataset & generator](https://doi.org/10.5281/zenodo.23600809) · [Publications](https://scholar.google.com/citations?user=Fdx6qOUAAAAJ) · [LinkedIn](https://www.linkedin.com/in/sami316/) · [Email](mailto:mdsamiul.hoque@utdallas.edu)

---

## Featured research

### ICMarkingSynthetic | First author
**Physics-informed guidelines and an openly available dataset for IC-marking inspection.** Accepted in *Electronics*, to appear.

Real defect images are difficult to obtain and annotate. I developed a generator that starts from **40 defect-free photographs** and produces **6,000 labeled images**, including scratches, contamination, missing text, smeared text and combinations.

- **Controlled construction.** Face and marking masks define where changes are allowed. Capture variation and defect-specific parameters control the resulting images.
- **Labels by construction.** Boxes, polygons, exact masks, severity levels and per-image provenance accompany the images.
- **Measured realism.** Contamination images were closer to real examples than the real-pixel baseline on **three of four reported similarity measures**. Scratch results were mixed.
- **Transparent evaluation.** The paper reports synthetic-to-real transfer and discloses the small real-image sample and calibration overlap.

[Explore samples](https://icmarkingsynthetic.github.io/) · [Download dataset and generator](https://doi.org/10.5281/zenodo.23600809) · [Read the preprint](https://doi.org/10.20944/preprints202610.3068.v1)

### Production-oriented visual inspection | First-author study
**Comparing accuracy with latency, memory and GPU energy.** Manuscript submitted.

I benchmarked model families and FP32/FP16 inference, examined ROI preprocessing, and tested an image-replay pipeline at **10, 20 and 30 images per second**.

| Measured result | Evaluation setting |
| --- | --- |
| **95.32% macro F1** | YOLO, held-out synthetic images, mean over three seeds |
| **12.4 ms mean processing time** | YOLO 640, FP32, RTX 4070 SUPER |
| **No observed deadline misses at 10 and 20 images/s** | YOLO 640 FP32 replay, including queue delays |
| **0.09% mean deadline misses at 30 images/s** | Same replay configuration |

These are desktop GPU and replay measurements, not a deployed production line. **Jetson Nano deployment is the next phase.**

### Skin-lesion classification and generative augmentation | Master's research
**Learning from limited and imbalanced medical images.**

I compared **EfficientNetB3, ViT and hybrid CNN–ViT models** on HAM10000, using hair removal, CLAHE, minority-class augmentation, weighted loss and test-time augmentation. EfficientNetB3 achieved **92.99% accuracy in the thesis evaluation**. In related master's projects, I used **PathoGAN and implemented CycleGAN** to generate additional skin-lesion images.

[Master's thesis on ProQuest](https://www.proquest.com/openview/a29552f48a58a19883f112687294d029/1?pq-origsite=gscholar&cbl=18750&diss=y)

---

## Selected computer-vision work

| Problem | Methods and contribution | Evidence |
| --- | --- | --- |
| Tomato-leaf disease classification | **First author.** ResNet50 and MobileNet feature extractors with an MLP classifier | [Paper](https://doi.org/10.1117/12.3053868) · [Code](https://github.com/RedHood316/Tomato-Leaf-Disease) |
| Satellite land-cover segmentation | **First author.** U-Net on OpenEarthMap, with preprocessing, geometric augmentation and focal-loss experiments | [Paper](https://doi.org/10.1117/12.3028330) |
| Brain MRI lesion identification | **Coauthor.** VAE-based classification and representation learning | [Paper](https://doi.org/10.1117/12.3027808) · [Code](https://github.com/RedHood316/VAE-Classifier-MS) |
| Brain MRI lesion segmentation | **Coauthor.** FCNN segmentation and comparison with a CVIPtools workflow | [Paper](https://doi.org/10.1117/12.3027815) |
| Canine bone-cancer thermography | **First author.** Filtering, adaptive histogram equalization and edge enhancement, with a reported **76.7% improvement in contrast-to-noise ratio** | [Paper](https://doi.org/10.1117/12.3053308) · [Code](https://github.com/RedHood316/Canine-Cancer-Detection) |

## Embedded and audio ML

- **Android audio classification.** Implemented C++ MFCC feature extraction and Java/TorchScript inference for an audio-classification pipeline on an ARM-based phone.
- **Hearing-aid personalization.** Developed a digital twin for comparing amplification settings across eight reference audiograms. First author of a survey on deployable ML for hearing-aid fitting in [IEEE Access](https://doi.org/10.1109/ACCESS.2026.3722303).

## Technical foundation

**Python · PyTorch · OpenCV · C++ · Java · TorchScript**  
Dataset generation and auditing · CNNs · Vision Transformers · U-Net/FCNN segmentation · VAE classification · GAN image generation · Controlled augmentation · FP16 inference · Latency, memory and GPU-energy measurement

PhD coursework includes **Embedded Systems and Applied DSP**. Master's coursework includes **Computer Vision, Analog Circuits, DSP and Microcontrollers**.

## More repositories

[SpaceNet7 projects](https://github.com/RedHood316/SpaceNet7_Projects) · [Learnable positional encoding](https://github.com/RedHood316/learnable-positional-encoding) · [FastAPI fraud detection](https://github.com/RedHood316/fastapi-fraud-detection) · [MLOps credit risk](https://github.com/RedHood316/mlops-credit-risk)

I also contributed to the [CVIPtools Windows application and website](https://cviptools.siue.edu/team.php).
