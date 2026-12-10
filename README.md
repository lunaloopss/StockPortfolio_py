# CodeAlpha_StockPortfolio
# 📊 Stock Portfolio Tracker

A simple, beginner-friendly command-line program written in Python that calculates the **total value of your stock investments**. Built as **Task 2** of my **Python Programming Internship at CodeAlpha**.

---

## 🎯 Goal

Build a simple stock tracker that calculates total investment based on manually defined stock prices.

## ✨ Features

- Uses a **hardcoded dictionary** of stock prices
- User enters **stock symbols and quantities**
- Calculates the **value of each stock** and the **total investment**
- Clear **welcome guide** explaining how to use the program
- Helpful commands: `help`, `list`, `cart`, `remove`, `done`
- **Input validation**: handles wrong symbols, letters, decimals, zero and negative numbers
- Optionally **saves results** to a `.txt` or `.csv` file
- Option to track multiple portfolios in one run

## 🧠 Concepts Used

| Concept | Where it is used |
|---|---|
| Dictionary | Stock prices and the user's portfolio |
| Input / Output | `input()` and `print()` |
| Basic arithmetic | price × quantity, running total |
| Loops & conditions | `while`, `for`, `if / elif / else` |
| Error handling | `try / except`, input validation |
| Functions | Modular, reusable code |
| File handling | Saving to `.txt` and `.csv` |

## 💹 Available Stocks (sample prices)

| Symbol | Company | Price (USD) |
|---|---|---|
| AAPL | Apple | 180 |
| TSLA | Tesla | 250 |
| GOOGL | Google (Alphabet) | 140 |
| MSFT | Microsoft | 370 |
| AMZN | Amazon | 150 |

> ⚠️ These are fixed sample prices for learning purposes, not live market data.

## 🚀 How to Run

1. Make sure **Python 3** is installed. Check with:
   ```bash
   python --version
   ```
2. Clone this repository:
   ```bash
   git clone https://github.com/lunaloopss/CodeAlpha_StockPortfolioTracker.git
   ```
3. Go into the project folder:
   ```bash
   cd CodeAlpha_StockPortfolioTracker
   ```
4. Run the program:
   ```bash
   python stock_tracker.py
   ```

No extra libraries are needed. It only uses Python's built-in modules (`datetime`, `csv`).

## 🕹️ How to Use

1. Type the **stock symbol** (example: `AAPL`)
2. Type **how many shares** you own (example: `10`)
3. Repeat for more stocks
4. Type `done` to see your total investment

### Commands

| Command | What it does |
|---|---|
| `list` | Show available stocks and prices |
| `cart` | See the stocks added so far |
| `remove` | Remove a stock added by mistake |
| `help` | Show the instructions again |
| `done` | Finish and view the total |

## 🖥️ Example Output

```
Enter stock symbol (or 'done' to finish): AAPL
  How many shares of AAPL do you own? (whole number, e.g. 10): 10
  ✅ Added 10 share(s) of AAPL. You now have 10 in total.

Enter stock symbol (or 'done' to finish): TSLA
  How many shares of TSLA do you own? (whole number, e.g. 10): 5
  ✅ Added 5 share(s) of TSLA. You now have 5 in total.

Enter stock symbol (or 'done' to finish): done

💼 YOUR PORTFOLIO SUMMARY
Stock      Qty       Price         Value
--------------------------------------------
AAPL        10      180.00      1,800.00
TSLA         5      250.00      1,250.00
--------------------------------------------
TOTAL INVESTMENT                3,050.00

🎉 You have invested a total of $3,050.00 across 2 stock(s).
```

## 💾 Saved Files

After the summary you can choose to save the result as:

- `portfolio_summary.txt`: a readable text report with date and time
- `portfolio_summary.csv`: a spreadsheet file you can open in Excel or Google Sheets

## 🔮 Future Improvements

- Fetch live stock prices using an API
- Add a graphical interface (GUI)
- Show profit/loss compared to the buying price
- Load and update a saved portfolio

## 👩‍💻 Author

**Poornima Gayathri**
GitHub: [@lunaloopss](https://github.com/lunaloopss)

## 🏢 About the Internship

This project was completed as part of the **Python Programming Internship at [CodeAlpha](https://www.codealpha.tech/)**.

---

⭐ If you found this project helpful, feel free to star the repo!
