# monte-carlo-portfolio-risk
Analyzing portfolio risk and the impact of stock correlation using Monte Carlo simulations in Python.
# Monte Carlo Portfolio Risk Simulation

## About the Project

This is my first quantitative finance project. I wanted to learn more about portfolio risk and understand how much of an impact correlation between stocks actually has on diversification.

I used Python and three years of historical stock data to simulate 10,000 possible outcomes for a $100,000 portfolio over one month.

## Portfolio

I chose five stocks across different industries:

- Apple (AAPL)
- Microsoft (MSFT)
- JPMorgan (JPM)
- ExxonMobil (XOM)
- Coca-Cola (KO)

Each stock was given an equal weight of 20%, or $20,000.

## What I Did

- Pulled three years of stock market data using yfinance.
- Calculated daily returns, annualized returns and volatility.
- Created a correlation matrix to see how the stocks move relative to each other.
- Used Cholesky decomposition to account for correlation in the simulations.
- Ran 10,000 Monte Carlo simulations over 21 trading days.
- Calculated Value at Risk (VaR) and Expected Shortfall (ES).
- Increased correlation between the stocks to see how it affected portfolio risk.

## Results

| Metric | Original | Stressed |
|---|---:|---:|
| Average correlation | 0.133 | 0.333 |
| 95% VaR | $4,626.49 | $6,038.86 |
| Expected Shortfall | $6,179.72 | $7,840.91 |

By increasing the average correlation by just 0.20, VaR increased by 30.53% and Expected Shortfall increased by 26.88%.

## What I Learned

What surprised me most was how much risk increased without changing the stocks, their individual volatility or how much money was invested in each one.

Before this project, I mainly thought of diversification as investing in different companies and industries. Now I understand why the correlation between those investments matters so much.

This project also helped me get more comfortable with Python, financial statistics and working with real market data.

## Tools Used

Python, NumPy, Pandas, Matplotlib, Seaborn, yfinance and Google Colab.

## How to Run

Open the notebook in Google Colab and run the cells in order. Since the code pulls historical market data automatically, the results may be different depending on when you run it.

## Limitations and Future Improvements

The model assumes that daily returns are normally distributed and uses historical data to estimate future risk. Obviously, real markets don't always behave this way.

I'd like to improve this project by testing different portfolio weights, using data from previous financial crises and exploring other ways to model extreme market losses.

This project was built for learning purposes as I continue exploring quantitative finance.
