# CoinMarketCap Live Scraper

This project is a live cryptocurrency scraper built with Python, Selenium, and BeautifulSoup.

It allows you to:

- Open CoinMarketCap in a real browser
- Manually scroll pages
- Navigate pagination from the UI
- Press `s` to scrape current page data
- Automatically refresh notebook output
- Scrape data from any page dynamically

---

# Features

- Live browser scraping
- Manual scrolling support
- Dynamic pagination support
- Real-time page detection
- Jupyter Notebook compatible
- Clean output refresh
- Selenium automation
- BeautifulSoup parsing

---

# Technologies Used

- Python
- Selenium
- BeautifulSoup4
- Keyboard
- ChromeDriver
- Jupyter Notebook / VS Code Notebook

---

# Installation

Clone the repository:

```bash
git clone https://github.com/your-username/your-repo-name.git
```

Move into the project folder:

```bash
cd your-repo-name
```

Install dependencies:

```bash
pip install selenium beautifulsoup4 keyboard
```

---

# Requirements

Make sure you have:

- Python installed
- Google Chrome installed
- ChromeDriver compatible with your Chrome version

Download ChromeDriver:

https://chromedriver.chromium.org/downloads

---

# Usage

Run the notebook or Python script.

The browser will open automatically.

## Workflow

1. Open CoinMarketCap
2. Scroll manually
3. Change pages manually from UI
4. Press `s`
5. Current page data will be scraped instantly

---

# Scraped Data

The scraper extracts:

- Rank
- Name
- Price
- 1 Hour Change
- 24 Hour Change
- 7 Day Change
- Market Cap
- 24h Volume
- Circulating Supply

---

# Example Output

```python
['1', 'BitcoinBTCBuy', '$77,679.07', '-0.12%', '+1.45%', '+5.21%', '$1.5T', '$20B', '19.8M BTC']
```

---

# Project Structure

```bash
project-folder/
│
├── scraper.ipynb
├── README.md
└── requirements.txt
```

---

# Future Improvements

- CSV Export
- Excel Export
- Database Integration
- Streamlit UI
- Fully Automatic Scrolling
- Data Visualization

---

# Website

https://coinmarketcap.com/

---

# License

This project is for educational purposes only.