# RockSafe-AI
Rockfall Prediction and Alert System

📌 Abstract
Rockfalls are a critical hazard in open-pit mining, posing risks to workers, equipment, and production continuity. Traditional monitoring methods—manual inspections or proprietary systems—are often reactive, costly, and lack predictive power.

This project introduces an AI-powered Rockfall Prediction and Alert System that lays the foundation for integrating geotechnical sensor data, environmental conditions, and digital terrain models into a unified predictive pipeline. Our prototype currently demonstrates a machine learning model trained on synthetic data and a backend + dashboard framework for visualizing rockfall risk and issuing alerts. Future extensions will connect real IoT sensors, drone imagery, and DEM datasets for field deployment.

🎯 Objectives

Develop a predictive model for rockfall risk using synthetic and real-world data.

Provide real-time alerts and risk visualization through a dashboard.

Reduce operational downtime by enabling proactive decision-making.

Ensure scalability and adaptability for different mine environments.

🛠 Methodology (Current Progress + Roadmap)

1. Data Acquisition (Planned)

IoT Sensors: vibration, slope angle, water content, weather.

Drone Surveys: high-resolution slope imagery.

DEM Data: terrain & elevation modeling.

2. Preprocessing & Integration (Prototype)

Generated a synthetic dataset simulating geotechnical and environmental parameters (slope angle, rainfall, pore pressure, displacement, strain, etc.).

Aligned features with patterns reported in research literature.

3. AI/ML Modeling (Prototype)

Implemented a RandomForestClassifier on synthetic data.

Achieved ~85% accuracy in distinguishing stable vs. rockfall-prone conditions.

Model pipeline ready for retraining with real mine datasets.

4. Visualization & Alerts (In Progress)

Dashboard mock-ups for real-time risk heatmaps and alerts.

FastAPI backend skeleton for predictions and notifications.

5. Deployment & Scalability (Planned)

On-premise APIs for mine sites.

Cloud/edge compatibility for remote deployments.

Integration with open-source tools (QGIS, Grafana, scikit-learn).

🌟 Unique Contributions

Pipeline-first approach: system designed for easy switch from synthetic → real data.

Cost-effective & open-source, reducing reliance on expensive proprietary tools.

Scalable modular design adaptable across different mine sites.

Roadmap for edge computing to handle offline alerting in low-connectivity zones.

📊 Impact & Benefits

Safety

Early risk prediction helps reduce fatalities and injuries.

Economic

Minimizes downtime and equipment loss.

Environmental

Supports sustainable mining by preventing large-scale collapses and reducing waste.

⚠️ Challenges & Mitigation

Limited access to real datasets → using synthetic data to bootstrap model training.

Multi-source data complexity → modular integration pipeline planned.

Connectivity in remote mines → roadmap includes edge-based offline alerts.

Model explainability → dashboard to include interpretable heatmaps and graphs.

📚 References

Gladious et al., ML-Based Prediction of Geotechnical Parameters for Slope Stability in Wet-Climate Iron Ore Mines, Nature Scientific Reports, 2025.

Farmakis et al., Slope-Scale Rockfall Susceptibility Modeling as a 3D Computer Vision Problem, MDPI, 2023.

Wang et al., Prediction of stability coefficient of open-pit mine slope based on AI deep learning algorithm, NLM, 2025.

Senanayake et al., Prediction of rockfall hazard in open pit mines using a regression-based machine learning model, ScienceDirect, 2024.
