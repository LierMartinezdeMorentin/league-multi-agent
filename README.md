# League of Legends Multi-Agent AI Environment

A reinforcement learning environment where AI agents learn to play League of Legends through multi-agent coordination and strategic decision-making.

## 🎯 Project Overview

This project creates a multi-agent AI system that simulates League of Legends gameplay. Agents learn to coordinate map movements, respond to objectives, and make strategic decisions in a team-based environment.

**Current Status**: Phase 1 - Basic 1v1 environment with movement and objective learning

## 🚀 Features

- **Multi-Agent Reinforcement Learning**: AI agents learning through PPO algorithm
- **Simplified LoL Map**: 2D representation of Summoner's Rift with lanes and objectives
- **Real-time Visualization**: PyGame-based visualizer to watch agent behavior
- **Team Coordination**: Communication channels between allied agents
- **Strategic Decision Making**: Agents learn based on game state, timers, and objectives

## 🛠️ Installation

### Prerequisites
- Python 3.8+
- pip package manager

### Setup
```bash
# Clone the repository
git clone https://github.com/yourusername/league-multi-agent.git
cd league-multi-agent

# Create and activate virtual environment
python -m venv league_env
source league_env/bin/activate  # On Windows: league_env\Scripts\activate

# Install dependencies
pip install -r requirements.txt
