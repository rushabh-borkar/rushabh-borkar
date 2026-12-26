<p>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./profile-art/header-dark.svg">
  <img src="./profile-art/header-light.svg" width="100%" alt="Rushabh Borkar | Machine learning and backend engineering | Hyderabad, India">
</picture>
</p>

I’m a **B.Tech student in Computer Science (AI & ML)** at IARE Hyderabad, graduating in 2029. I build computer vision systems and Python APIs. I like digging into the mistakes that high accuracy can hide.

**Open to ML engineering internships** &nbsp; · &nbsp; [Email](mailto:rushabh.borkar12@gmail.com) &nbsp; · &nbsp; [LinkedIn](https://www.linkedin.com/in/rushabh-borkar/) &nbsp; · &nbsp; [LeetCode](https://leetcode.com/u/LunarX/)

## Selected projects

### [Elliptic](https://github.com/rushabh-borkar/GNN-based-fraud-detection) · Fraud detection on transaction graphs

Do neighboring transactions help identify illicit Bitcoin transfers? I [compared five models](https://github.com/rushabh-borkar/GNN-based-fraud-detection/blob/main/experiment.py) on a graph of **203,769 transactions**. With the same 21 features and chronological splits, the random forest led on validation average precision.

<p>
<a href="https://github.com/rushabh-borkar/GNN-based-fraud-detection/blob/main/results/runs.csv">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="./profile-art/elliptic-dark.svg">
    <img src="./profile-art/elliptic-light.svg" width="600" alt="Mean validation average precision over three seeds. Random forest 0.7103, MLP 0.6308, GraphSAGE 0.5623, 2-layer GCN 0.2986, 4-layer GCN 0.2424.">
  </picture>
</a>
</p>

On later data, the forest was [**94.75% accurate**](https://github.com/rushabh-borkar/GNN-based-fraud-detection/blob/main/results/metrics.json) but missed **376 of 636** illicit transactions. In the [final seven periods](https://github.com/rushabh-borkar/GNN-based-fraud-detection/blob/main/results/errors_by_period.csv), it caught just 2 of 169.

`PyTorch Geometric` `scikit-learn` `TreeSHAP`

### [Retina Atlas](https://github.com/rushabh-borkar/Diabetic-retinopathy-detection) · Diabetic retinopathy grading

I trained ResNet-18 to grade retinal photos on a five-level scale and built a [3D viewer](https://github.com/rushabh-borkar/Diabetic-retinopathy-detection/blob/main/retina_atlas/index.html). When I tested the [API](https://github.com/rushabh-borkar/Diabetic-retinopathy-detection/blob/main/api.py) on held-out photos, the model matched **298 of 366 grades (81.4%)**. This is an educational prototype.

`PyTorch` `OpenCV` `FastAPI`

### [GuardianX](https://github.com/rushabh-borkar/GuardianX) · Live camera alerts

A fire can appear in hundreds of consecutive video frames. I added a [10-second cooldown](https://github.com/rushabh-borkar/GuardianX/blob/main/backend/app/ai/incident_manager.py) per camera and incident type so the prototype can suppress repeated detections without muting the entire feed.

`YOLOv8` `OpenCV` `WebSockets`

### [Telco churn](https://github.com/rushabh-borkar/ChurnPrediction) · Prediction service

I [compared logistic regression and XGBoost](https://github.com/rushabh-borkar/ChurnPrediction/blob/main/code.ipynb) and tested a 50/50 blend of their predictions. My [API](https://github.com/rushabh-borkar/ChurnPrediction/blob/main/main.py) returns the churn probability and the cutoff so the Streamlit app can show how it classified each customer. [Docker Compose](https://github.com/rushabh-borkar/ChurnPrediction/blob/main/docker-compose.yml) starts both services.

`XGBoost` `FastAPI` `Docker`

## What I’m working on

- **Language models** — I’ve built a Transformer block in PyTorch. I’m working through next-token prediction and training loss, and learning how agents call tools.
- **EV charging** — I built a simulator that tracks charging costs and penalizes a missed charge target at departure. Next I’ll compare a reinforcement learning policy with simple charging schedules.
- **Open source** — I [reported a data-loading bug in Neural-LAM](https://github.com/mllam/neural-lam/issues/963) and tested a Zarr 3 workaround that let me generate all eight graph files for the DANRA weather example.

## More code

[Expense splitting in Java](https://github.com/rushabh-borkar/splitwise-java) &nbsp; · &nbsp; [Logistic regression from scratch](https://github.com/rushabh-borkar/Near-Earth-Asteroid-Hazard-Classification-using-Logistic-Regression) &nbsp; · &nbsp; [NumPy exercises](https://github.com/rushabh-borkar/TensorTonic-Solutions)

<details>
<summary>Contribution snake</summary>
<br>
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/rushabh-borkar/rushabh-borkar/output/github-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/rushabh-borkar/rushabh-borkar/output/github-snake.svg" width="100%" alt="Snake animation following my GitHub contributions">
</picture>
</details>
