# 🚖 Autonomous Taxi — Reinforcement Learning with Q-Learning

## 📖 Project Description

This repository contains an implementation of a **Reinforcement Learning (RL) agent** trained to solve the **Taxi-v3** environment using **Q-Learning**, one of the foundational reinforcement learning algorithms.

The goal of the agent is to navigate a **grid-based city**, efficiently **pick up a passenger**, and **transport them from location A to location B** while maximizing cumulative reward. The agent learns an optimal policy through interaction with the environment using a discrete **state–action value (Q) table**, implemented entirely from scratch.

This project was completed as part of the **Hugging Face Deep Reinforcement Learning Course**, where Q-Learning is applied to classic **Gymnasium toy-text environments** to build a strong conceptual foundation in reinforcement learning.

Detailed documentation of the Taxi-v3 environment can be found here:  
👉 https://gymnasium.farama.org/environments/toy_text/taxi/

---

## 🎯 Objectives

- Implement **Q-Learning from scratch** without using RL libraries
- Train an agent to solve the **Taxi-v3** environment
- Learn optimal navigation, pickup, and drop-off strategies
- Maximize cumulative reward while minimizing illegal actions

---

## 🧠 Reinforcement Learning Approach

- **Algorithm:** Q-Learning (value-based, off-policy)
- **State Space:** Discrete (taxi position, passenger location, destination)
- **Action Space:** Discrete (move, pickup, drop-off)
- **Exploration Strategy:** ε-greedy
- **Environment:** Taxi-v3 (Gymnasium)

---

## 🛠️ Project Structure

