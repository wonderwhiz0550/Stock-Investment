# Expectation Investing: Stock Valuation Tool

A Streamlit app that estimates what a stock is worth using a **Monte Carlo discounted-cash-flow (DCF) model**, then adds an **AI-written qualitative brief** (technology, geopolitics, macro, legal, management). It supports **US** and **Indian (NSE/BSE)** stocks.

> **Disclaimer:** This project is for education and research. It is not investment advice. Outputs depend entirely on the assumptions you set and on third-party data that may be incomplete or wrong. Verify against company filings before making any decision.


## Features

- **Monte Carlo DCF:** 10,000 simulated valuations per run, showing a range of outcomes instead of a single number.
- **Market presets:** US (S&P 500 beta, USD) and India (Nifty 50 beta, INR), with sensible slider defaults for each.
- **Probabilistic outputs:** median intrinsic value, chance that value exceeds price, margin of safety, and a 95% range.
- **Data-quality warnings:** flags negative FCF, banks and REITs, ADR currency mismatches, missing capex, dual-class share counts and heavy stock-based compensation.
- **Optional SBC adjustment:** deduct stock-based compensation from free cash flow (useful for US tech).
- **AI strategic brief:** a 500-word, search-grounded analysis from Gemini, with automatic fallback to OpenAI if Gemini's quota is reached.
- **Fully adjustable:** growth, discount rate, terminal value method, exit multiple and simulation settings are all sliders.

## How it works

1. **Fetch data** (via `yfinance`): price, trailing-twelve-month revenue, free cash flow, share count and beta (3-year weekly regression against the market index).
2. **Cost of equity (CAPM):** `risk-free rate + beta × (market return − risk-free rate)`.
3. **Project cash flows:** revenue grows at the base rate for the high-growth years, then fades linearly to the terminal growth rate. FCF = revenue × FCF margin.
4. **Terminal value:** either perpetual growth, `FCF × (1+g) / (r−g)`, or an exit multiple on terminal-year FCF.
5. **Discount and divide by shares.** The model uses free cash flow to equity discounted at cost of equity, so no net-debt adjustment is applied.
6. **Monte Carlo:** growth, discount rate, terminal growth, FCF margin and exit multiple are each randomised around your assumptions, and every run's result is kept.

### Reading the results

| Output | Meaning |
|---|---|
| **Intrinsic Value (median)** | Middle of all simulated values. The headline estimate. |
| **Valuation** | *Undervalued* if price is below 90% of the median, *Overvalued* above 110%, otherwise *Fairly Priced*. |
| **Chance value > price** | Share of simulations where value exceeds the market price, under your assumptions. It is not a real-world probability. |
| **Margin of Safety** | (median − price) ÷ median. |
| **Cost of Equity** | The discount rate used. |
| **95% range** | 2.5th to 97.5th percentile of simulated values. A wide range means low confidence. |
| **Base case** | A single run with every input at its exact assumption. |
| **Warnings** | Data-quality and model-fit checks. Read these first. |

## Project structure

```
├── app_streamlit.py              # Streamlit front end
├── ExpectationInvesting_Code.py  # Valuation engine, data fetching, AI brief
├── requirements.txt
└── README.md
```

`evaluate_stock(ticker, config)` is the engine's single entry point. It returns `(result, status, plot_path)`, so you can use it without Streamlit's UI.

## Getting started

**Requirements:** Python 3.9 or newer.

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
pip install -r requirements.txt
```

`requirements.txt`:

```
streamlit>=1.29
yfinance
numpy
pandas
matplotlib
google-genai
openai
```

### API keys

The valuation works without any keys. Keys are only needed for the AI brief. Create `.streamlit/secrets.toml` (do **not** commit this file):

```toml
GOOGLE_API_KEY = "your-gemini-key"
OPENAI_API_KEY = "your-openai-key"   # optional fallback
```

Environment variables with the same names also work. Add `.streamlit/secrets.toml` to your `.gitignore`.

### Run

```bash
streamlit run app_streamlit.py
```

## Deploying on Streamlit Community Cloud

1. Push the repo to GitHub.
2. In [Streamlit Community Cloud](https://share.streamlit.io), create a new app and select `app_streamlit.py` as the main file.
3. Under **Advanced settings → Secrets**, paste the contents of your `secrets.toml`.

Free-tier apps sleep after inactivity, so the first load after a pause can be slow.

## Configuration

Defaults live in the `config` dictionary and `MARKET_PRESETS` in `ExpectationInvesting_Code.py`. Most can be changed from the app's sidebar tabs.

| Setting | Default | Notes |
|---|---|---|
| `market` | `US` | `US` or `IN` |
| `high_growth_period` / `transition_period` | 8 / 5 years | Growth fades linearly after the high-growth stage |
| `terminal_method` | `exit_multiple` | The app's radio button defaults to `perpetual_growth` |
| `exit_multiple` | 20 | Price-to-FCF multiple on terminal-year FCF |
| `sensitivity_range` | 0.04 | Scales the spread of all simulated inputs |
| `num_monte_carlo_sims` | 10,000 | |
| `adjust_for_sbc` | `False` | Deduct stock-based compensation from FCF |
| `random_seed` | `None` | Set an integer for reproducible runs |
| `gemini_model` / `openai_model` | `gemini-2.5-flash` / `gpt-4.1` | Change if a model name is unavailable on your account |
| `ai_provider_order` | `["gemini", "openai"]` | Providers are tried in order. Missing keys and providers over quota are skipped |

The US preset uses a 5.0% risk-free rate (10-year Treasury) and the India preset 7.2% (10-year G-Sec). Update these as yields change, because every cost-of-equity figure depends on them.

## Limitations

- **Assumption-driven.** The spreads used in the simulation are chosen by the author and are not measured from the company, so the "range" reflects assumed uncertainty, not a statistical forecast.
- **Constant FCF margin.** A company at a temporary margin peak or trough has that margin extrapolated for 13 years.
- **Independent inputs.** Growth, discount rate and margin vary independently, which slightly understates real-world dispersion.
- **Unsuitable for some companies.** Banks, insurers, brokers and REITs need different methods, and loss-making companies cannot be valued on current FCF. The app warns in these cases.
- **Data source.** `yfinance` uses Yahoo Finance's unofficial endpoints. It can be rate-limited or return incomplete data, and Yahoo does not license it for commercial use. Use a licensed data provider for anything public or commercial.
- **AI brief.** Generated text can contain errors. Treat it as a starting point for research and check figures against filings.


## License

Add a license of your choice (for example MIT) as a `LICENSE` file, and update this section.
