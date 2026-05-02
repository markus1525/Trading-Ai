# Make.com Automation Scenario

This document describes how to set up the Make.com (formerly Integromat) scenario to receive trade signals from the AI Agent and forward them to Telegram.

## Scenario Overview

The scenario consists of two main modules:
1.  **Custom Webhook**: Receives the trade signal data from the Python AI Agent.
2.  **Telegram Bot**: Sends a formatted message to your specified Telegram channel or chat.

## Setup Instructions

### 1. Create a New Scenario
- Log in to your [Make.com](https://www.make.com/) account.
- Click on **"Create a new scenario"**.

### 2. Add the Webhook Module
- Search for **"Webhooks"** and select the **"Custom webhook"** trigger.
- Click **"Add"** to create a new webhook. Give it a name (e.g., "Trading AI Signal").
- Copy the provided **Webhook URL**.
- **Important**: Paste this URL into your `.env` file as `MAKE_WEBHOOK_URL`.
- Click **"Determine data structure"** and run your Python script once to send a test signal, or manually send a POST request to the URL with a JSON body like:
    ```json
    {
      "pair": "EUR/USD",
      "action": "BUY",
      "price": 1.0850,
      "rsi": 28.5,
      "reason": "RSI indicates oversold condition."
    }
    ```

### 3. Add the Telegram Bot Module
- Click the **"+"** icon to add another module.
- Search for **"Telegram Bot"** and select the **"Send a text message or a reply"** action.
- **Connection**: Click **"Add"** to connect your Telegram Bot. You will need your **Bot Token** from [@BotFather](https://t.me/botfather).
- **Chat ID**: Enter the Chat ID where you want to receive signals. You can get this by messaging [@userinfobot](https://t.me/userinfobot).
- **Text**: Format the message using the data from the Webhook module. Example:
    ```text
    🚀 **New Trade Signal** 🚀
    
    **Pair**: {{1.pair}}
    **Action**: {{1.action}}
    **Price**: {{1.price}}
    
    **Technical Analysis**:
    - RSI: {{1.rsi}}
    - Reason: {{1.reason}}
    ```
- **Parse Mode**: Select **"Markdown"** or **"HTML"**.

### 4. Save and Activate
- Click **"Save"**.
- Toggle the **"Scheduling"** switch to **"ON"**.

## Data Structure Expected by Webhook

The Python agent sends a JSON object with the following fields:

| Field | Type | Description |
| :--- | :--- | :--- |
| `pair` | String | The trading pair (e.g., "BTC/USDT", "EUR/USD") |
| `action` | String | "BUY", "SELL", or "NEUTRAL" |
| `price` | Number | Current market price |
| `rsi` | Number | Relative Strength Index value |
| `macd` | Object | MACD line, Signal line, and Histogram values |
| `bbands` | Object | Upper, Middle, and Lower Bollinger Band values |
| `news_impact` | String | "High", "Medium", or "Low" |
| `reason` | String | Detailed explanation for the signal |
