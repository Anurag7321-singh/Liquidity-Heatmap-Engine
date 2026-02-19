pip install -r requirements.txt
python main.py

# Liquidity Heatmap Engine

## Creator/Developer
**Anurag Pratap Singh**

## What is this project about?
```markdown
Liquidity Heatmap Engine is a quantitative finance project that simulates and visualizes Level 2 order book dynamics using an animated liquidity heatmap. The system models order book imbalance, volume clustering, and liquidity walls to provide insights into market microstructure behavior.

## Microstructure Theory
Market microstructure studies how trades, orders, and prices interact in financial markets. Level 2 order books show bid and ask prices with their volumes, revealing liquidity and trading activity. Imbalance, clustering, and liquidity walls are critical for understanding price movement and market depth.

- **Order Book Imbalance:** Measures the difference between bid and ask volumes, indicating buying/selling pressure.
- **Volume Clustering:** Identifies price levels with unusually high volume, often signaling support/resistance.
- **Liquidity Walls:** Large orders at specific prices that can halt or accelerate price movement.

## Features
- Simulates dynamic Level 2 order book data
- Computes imbalance, clustering, and liquidity walls
- Animated heatmap visualization (price vs time)
- Real-time stats and indicators
- Modular, clean, and visually impressive code

## Structure
- `main.py`: Entry point
- `orderbook_simulator.py`: Order book simulation logic
- `visualization.py`: Visualization and animation

## What I Learned

- Market microstructure fundamentals  
- Order book imbalance modeling  
- Liquidity clustering detection  
- Financial data visualization techniques  
- Simulation of dynamic trading environments
## 🚀 Future Improvements

- Integrate real-time crypto exchange order book data  
- Add order flow imbalance indicators  
- Implement price impact modeling  
- Optimize performance using vectorized computation  
- Deploy as an interactive web dashboard (Streamlit)


## License
MIT