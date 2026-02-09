# 🕵️ The Early Alpha: Institutional Flow Radar

**The Early Alpha** is an advanced algorithmic trading workflow designed to detect and analyze aggressive institutional "Smart Money" in the US options market. By integrating real-time flow data with LLM-based sentiment analysis, it filters out market noise and identifies high-conviction "Pristine" signals for Telegram distribution.

---

## 🚀 Key Features

* **Smart Money Ingestion**: Connects to the **Unusual Whales API** to capture "Sweep" trades with high premiums (>$500k) and significant Volume/OI ratios.
* **Intelligent Noise Filtering**: Automatically filters out "Deep ITM" trades often used for hedging, focusing on aggressive directional positioning.
* **AI Catalyst Verification**: Leverages **Perplexity AI** to perform 24h news scans, determining if a move is driven by public news or unexplained institutional interest.
* **Institutional Narratives**: Uses **Anthropic's Claude 4.5** to generate cold, observational micro-copy for Telegram logs.
* **Campaign Management**: Registers signals in a PostgreSQL database, tracks institutional accumulation over time, and maintains persistent Telegram threads via `reply_to_message_id`.

---

## 🏗️ Technical Architecture

The system operates across three distinct layers:

1. **Ingestion Layer**: Scheduled every 5 minutes during US market hours to pull fresh flow alerts based on specific premium and DTE filters.
2. **Analysis Layer**: Deduplicates tickers and classifies signals into categories: **NEW**, **STRATEGY SHIFT**, or **MAJOR ACCUMULATION**.
3. **Reporting Layer**: Formats data into HTML-ready Telegram messages, ensuring only high-conviction signals are published while secondary data is logged to the database.

---

## 📊 Database Schema (PostgreSQL)

To run this workflow, you must initialize the `signals_history` table in your PostgreSQL database (e.g., Supabase):

```sql
CREATE TABLE public.signals_history (
    id SERIAL PRIMARY KEY,
    timestamp TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP,
    ticker VARCHAR(10),
    strategy_tier TEXT,
    status VARCHAR(50), -- PRISTINE, ACCUMULATION, UPDATE, NEWS
    intent TEXT,
    entry_price_stock NUMERIC,
    entry_price_option NUMERIC,
    call_premium NUMERIC DEFAULT 0,
    put_premium NUMERIC DEFAULT 0,
    campaign_hash TEXT,
    signal_date DATE DEFAULT CURRENT_DATE,
    telegram_message_id BIGINT,
    prediction_reason TEXT,
    result_status VARCHAR(50) DEFAULT 'PENDING',
    UNIQUE (ticker, signal_date, campaign_hash)
);

```

---

## ⚙️ Installation & Setup

### Prerequisites

* **n8n** (Self-hosted or Cloud).
* **Unusual Whales API Key** (Basic tier).
* **Anthropic API Key** (Claude 4.5 Sonnet).
* **Perplexity API Key**.
* **Telegram Bot Token** and Chat ID.

### Setup Steps

1. **Import**: Import the provided `The_Early_Alpha_Institutional_Flow_Radar_Sanitized.json` file into n8n.
2. **Credentials**: Configure your n8n credentials for Postgres, Anthropic, Perplexity, and Telegram.
3. **Environment Variables**: In the `Init Runtime Vars` node, set your Unusual Whales API Key as a Bearer token.
4. **Timezone**: Ensure your workflow timezone is set to `Europe/Warsaw` (or your local equivalent) to match US market hours (15:30 - 22:00 CET).

---

## 🤝 Disclaimer

This project is for educational and informational purposes only. Trading options involves significant risk. The author is not responsible for any financial losses incurred through the use of this software. **This is not financial advice.**