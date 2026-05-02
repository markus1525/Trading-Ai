# Trading AI Agent

## Overview

This project implements a Trading AI Agent designed to analyze trading charts from uploaded images, incorporate technical indicators, analyze forex news for market sentiment, and deliver trade signals to Telegram via a Make.com automation platform.

## Features

-   **Chart Analysis**: Processes uploaded trading chart images to extract relevant data (currently a placeholder, requires advanced image processing/OCR or a dedicated ML model).
-   **Technical Indicators**: Calculates popular technical indicators such as RSI (Relative Strength Index), MACD (Moving Average Convergence Divergence), and Bollinger Bands.
-   **Forex News Analysis**: Analyzes news headlines and content to gauge potential market impact and direction (currently a placeholder, intended for LLM integration).
-   **Telegram Trade Signals**: Sends actionable trade signals to a specified Telegram channel or chat through a Make.com webhook integration.
-   **Modular Design**: Designed for easy extension and integration with various data sources and signal delivery methods.

## Technologies Used

-   **Python**: Core programming language.
-   **Pillow, OpenCV**: For image processing (though current implementation uses dummy data).
-   **Pandas, Pandas-TA-Classic**: For data manipulation and technical indicator calculations.
-   **Requests**: For sending HTTP requests to the Make.com webhook.
-   **python-dotenv**: For managing environment variables.
-   **Make.com (formerly Integromat)**: For automation and connecting to Telegram.

## Setup Instructions

### 1. Clone the Repository

```bash
git clone https://github.com/markus1525/Trading-Ai.git
cd Trading-Ai
```

### 2. Set up Python Environment

It is recommended to use a virtual environment.

```bash
python3 -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 3. Configure Environment Variables

Create a `.env` file in the root directory of the project based on the `.env.example` file:

```bash
cp .env.example .env
```

Edit the `.env` file and fill in the following:

-   `MAKE_WEBHOOK_URL`: The URL of your Make.com webhook (obtained in the Make.com setup).
-   `TELEGRAM_BOT_TOKEN`: Your Telegram Bot token (if you choose to send signals directly via Python, otherwise Make.com handles this).
-   `TELEGRAM_CHAT_ID`: Your Telegram Chat ID (if you choose to send signals directly via Python).
-   `TRADINGVIEW_API_KEY`: Your TradingView API key (if you integrate with TradingView for data).
-   `OANDA_API_KEY`: Your Oanda API key (if you integrate with Oanda for data).

### 4. Make.com Scenario Setup

Follow the detailed instructions in `MAKE_SCENARIO.md` to set up your Make.com scenario for receiving signals and sending them to Telegram.

### 5. Running the AI Agent

To run the main script (currently with dummy data for demonstration):

```bash
python src/main.py
```

## Future Enhancements

-   Integration with actual chart data sources (e.g., TradingView API, Oanda API).
-   Advanced image processing and OCR for extracting OHLC data from chart images.
-   Integration with Large Language Models (LLMs) for sophisticated news sentiment analysis and market prediction.
-   More complex trading strategies and signal generation logic.
-   User interface for uploading images and monitoring signals.

## Contributing

Contributions are welcome! Please feel free to fork the repository, create a new branch, and submit a pull request.

## License

This project is licensed under the MIT License - see the LICENSE file for details (if applicable).
