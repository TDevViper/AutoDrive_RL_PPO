# 🚗 AutoDrive_RL_PPO — Self-Driving Car Agent using PPO  

Part of my **#100DaysOfCode** journey (🗓️ Day 8)  
Trained a deep reinforcement-learning agent to autonomously drive in **Gymnasium’s CarRacing-v3** environment using **Proximal Policy Optimization (PPO)**.

---

## 🧠 Project Overview
AutoDrive_RL_PPO is an applied reinforcement-learning project that teaches a virtual car to drive using only visual inputs (96 × 96 RGB frames).  
The agent learns from trial and error, optimizing steering, acceleration, and braking to maximize long-term rewards.

---

## ⚙️ Tech Stack

| Layer | Tools / Libraries |
|-------|--------------------|
| RL Framework | **Stable-Baselines3 (PPO)** |
| Environment | **Gymnasium – CarRacing-v3** |
| Physics Engine | **Box2D (modern build)** |
| Visualization | **pygame**, **moviepy**, **OpenCV** |
| Logging | **TensorBoard** |
| Runtime | **Google Colab GPU (CUDA)** |

---

## 🧩 Features
✅ CNN-based PPO agent for continuous control  
✅ Real-time rendering and video recording  
✅ TensorBoard logs for reward / loss visualization  
✅ Easy to run on Colab (single notebook workflow)  
✅ Fully reproducible training setup  

---

## 🚀 Getting Started

### 🔹 Colab
Simply open the notebook and run all cells:  
[**▶ Open in Google Colab**](https://colab.research.google.com/github/TDevViper/AutoDrive_RL_PPO/blob/main/AutoDrive_RL_PPO.ipynb)

### 🔹 Local Setup
```bash
git clone https://github.com/TDevViper/AutoDrive_RL_PPO.git
cd AutoDrive_RL_PPO
pip install -r requirements.txt
python train.py
