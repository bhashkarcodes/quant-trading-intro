# Data Science Meets the Market: A Beginner's Intro to Quant Trading

A 4-week, beginner-friendly project under **WiDS 6.0** (Quantitative Analytics). We use Python and real market data to see how data science is used in trading, and how to tell a strategy that works from one that just got lucky.

You do not need a finance background. You do not need to be good at maths. If you can write a basic Python loop and you are curious about markets, you are good to go.

---

## What this project is (and isn't)

This is **not** a course that tries to cover all of quant finance in 4 weeks. That would be impossible, and honestly not very useful.

The idea is simpler. In 4 weeks you get a feel for how quant research is done, build a few small things yourself, and figure out which part you enjoy the most. After that, you can keep going in whatever direction interests you. A list of next steps is at the bottom of this page.

It is a **guided project**. You get resources and weekly check-ins, and you build your own version at your own pace.

---

## Quick details

| | |
|---|---|
| Domain | Quantitative Analytics |
| Category | Guided Project |
| Duration | 4 weeks |
| Time needed | About 6 hours per week |
| Mentees | 10 to 12 |
| Mentor | [Your Name] |

---

## Prerequisites

- Basic Python (variables, loops, functions). If you are still learning, that is okay, you can pick it up along the way.
- No finance, statistics or ML background needed. Everything is explained from scratch.
- A laptop and an internet connection. We will use Google Colab, so there is nothing heavy to install.

---

## The 4 weeks

### Week 1: Getting comfortable with market data
Pull real stock prices using Python, plot them, and learn the basic ideas of returns, volatility and correlation.
👉 [Week 1 resources](./Week_1/README.md)

### Week 2: Spotting patterns
Trends, moving averages and a basic intro to time series. We also look at why predicting prices is harder than it sounds.

### Week 3: Your first strategy
Code a simple strategy like a moving average crossover, backtest it on past data, and learn how to check whether it really works. We also cover the common ways backtests go wrong, like overfitting and look-ahead bias.

### Week 4: A taste of ML and a mini project
Try a very simple machine learning model on price data, then wrap up with a small project of your choice and share what you found.

*Resources for Weeks 2 to 4 will be added here as the project goes on.*

---

## How it works

1. Each week, a folder with resources and a small assignment is added to this repo.
2. Go through the material in your own time. Around 4 hours is enough.
3. Do the weekly assignment and push your work (instructions are in each week's folder).
4. We have a short weekly check-in to clear doubts and talk about what you found.

Stuck on something? Ask. Nobody here expects you to know everything already.

---

## Repo structure

```
.
├── README.md
├── Week_1/
│   └── README.md
├── Week_2/
├── Week_3/
└── Week_4/
```

---

## Setup

The easiest way is [Google Colab](https://colab.research.google.com), which runs in your browser and needs no installation.

If you prefer running things locally:

```bash
pip install numpy pandas matplotlib yfinance
```

---

## Where to go after this

Once you finish, pick whichever direction sounds fun:

- **Time series models**: ARIMA, GARCH, cointegration and pairs trading
- **Portfolio theory**: Markowitz optimisation, risk measures like VaR
- **ML for finance**: feature engineering, tree-based models, LSTMs
- **Better backtesting**: proper frameworks like vectorbt or backtrader
- **Options and derivatives**: Black-Scholes and the Greeks

Some good places to continue:

- QuantStart (articles and tutorials)
- *Advances in Financial Machine Learning* by Marcos Lopez de Prado
- Quantopian lecture series (available archived online)

---

## Disclaimer

This project is for learning only. Nothing here is financial advice, and a strategy that works on past data can easily fail with real money. Please do not trade real money based on what you build here.

---

## Contact

Questions or ideas? Reach out to [Your Name] at [your email or handle].
