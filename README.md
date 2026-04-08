<div align="center">
  <h1>🎮 Snake AI: Deep Reinforcement Learning</h1>
  <p>Teach an AI to play the classic Snake game using Deep Q-Learning from scratch! PyTorch + Pygame</p>
  
  ![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
  ![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
  ![Pygame](https://img.shields.io/badge/Pygame-f0e68c?style=flat&logo=python&logoColor=black)
</div>

## 🌟 What is this project?

This project implements an autonomous AI agent that learns how to play the classic Snake game. It utilizes **Reinforcement Learning**, specifically **Deep Q-Learning**, to train a Neural Network built with PyTorch. The environment is custom-built from the ground up using Pygame.

As the AI plays, it learns through trial and error—being rewarded for eating the food and penalized for hitting the walls or itself.

This is based on the fantastic [Python Reinforcement Learning Tutorial series](https://www.youtube.com/playlist?list=PLqnslRFeH2UrDh7vUmJ60YrmWd64mTTKV).

## 🚀 Getting Started

It is super easy to get this running! Follow the steps below.

### 1. Requirements 

If you are running this on a completely fresh laptop, you first need to have **Python** installed:
- Download Python from the [official website](https://www.python.org/downloads/) and install it.
- **Important:** During installation, make sure to check the box that says **"Add Python to PATH"**.

### 2. Install Dependencies

Once Python is installed, open your terminal (Command Prompt, PowerShell, or Terminal) and navigate to this folder. Run the following command to install everything needed instantly:

```bash
pip install -r requirements.txt
```

### 3. Run the AI Agent 🧠

Once the dependencies are installed, you can watch the AI learn and get better over time!

```bash
python agent.py
```
A window will pop up showing the Snake game, along with a live matplotlib graph showing the AI's training progress.

### 4. Play it yourself (Optional) 🕹️

If you just want to play the classic game like a human:

```bash
python snake_game_human.py
```

## 📂 Project Structure

- `agent.py`: The reinforcement learning agent using Q-Learning. Run this to train the AI.
- `model.py`: The deep neural network architecture built using PyTorch.
- `game.py`: The Pygame environment tailored for the AI agent to interact with.
- `snake_game_human.py`: A playable version of the game.
- `helper.py`: Provides real-time plotting of the agent's scores during training.

Happy Coding! 🐍
