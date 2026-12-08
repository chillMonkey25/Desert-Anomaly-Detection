# Detecting Previously Unseen Objects in Desert Terrain

**CS 566: Computer Vision · University of Wisconsin–Madison · Fall 2026**
Aditya Dharap · Aarav Agrawal · Samarth Lamba · Shafi Khandakar

🌐 **Project website:** https://chillmonkey25.github.io/Desert-Anomaly-Detection/

## About
For the University Rover Challenge, our rover must find small objects on desert terrain
that are only revealed shortly before the competition. We detect them as anomalies: a
convolutional autoencoder learns what normal terrain looks like, and regions it cannot
reconstruct are flagged. A memory module uses earlier video frames to filter out shadows
and glare. The system is designed to run in real time on a Jetson Orin Nano.

## Reports
- [Project Proposal](CS566_Project_Proposal.pdf)
- [Midterm Report](CS566_Midterm_Report.pdf)

## References
1. Mujkic et al. (2022). *Anomaly Detection for Agricultural Vehicles Using Autoencoders.* Sensors. https://doi.org/10.3390/s22103608
2. Biardeau et al. (2026). *Unsupervised Memory-Enhanced Video Transformers: Obstacle detection for autonomous agricultural rover.* arXiv. https://arxiv.org/abs/2606.26151v1
3. MADMAX dataset: https://datasets.arches-projekt.de/morocco2018/
