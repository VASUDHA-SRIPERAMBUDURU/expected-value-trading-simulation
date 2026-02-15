# Expected Value Trading Strategy Simulation

## Overview
This project simulates a probabilistic trading strategy using a Bernoulli distribution to model binary trade outcomes (win/loss). The goal is to validate theoretical expected value through large-scale Monte Carlo simulation.

## Key Concepts
- Expected Value (EV)
- Law of Large Numbers
- Bernoulli Distribution
- Long-run convergence behavior

## Methodology
- Simulated 10,000+ trades using SciPy Bernoulli distribution
- Converted binary outcomes into profit/loss values
- Computed theoretical and empirical expected value
- Analyzed cumulative profit dynamics
- Visualized convergence behavior using Matplotlib

## Tools Used
- Python
- NumPy
- Pandas
- SciPy
- Matplotlib

## Results
The empirical average profit per trade converges toward the theoretical expected value as the number of trades increases, validating the Law of Large Numbers.

## How to Run
1. Install required libraries:
   pip install numpy pandas matplotlib scipy

2. Run the Python script:
   python expected_value_trading_simulation.py
