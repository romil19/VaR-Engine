# VaR-Engine
Python-based multi-asset Portfolio Value-at-Risk (VaR) engine using covariance-based risk modeling, parametric VaR estimation, and asset-level risk decomposition.

# Portfolio Value-at-Risk (VaR) Engine

A Python-based quantitative risk modeling project that computes portfolio-level Value-at-Risk (VaR) and asset-level risk contributions using historical equity market data.

## Overview

This project implements a multi-asset portfolio risk engine using parametric VaR methodology. Historical price data is fetched automatically using Yahoo Finance, transformed into log returns, and used to estimate portfolio risk via covariance-based modeling.

The model quantifies:

- Portfolio market risk (Parametric VaR)
- Portfolio volatility using covariance matrices
- Marginal and Component VaR contributions
- Asset-level beta and risk attribution

## Key Features

- Automated financial data ingestion using `yfinance`
- Log-return based risk modeling
- Covariance and correlation estimation
- Parametric VaR calculation (95% confidence)
- Marginal VaR and Component VaR decomposition
- Portfolio risk attribution across assets

## Methodology

1. Download historical adjusted closing prices
2. Compute log returns
3. Estimate covariance matrix
4. Compute portfolio volatility:
   
   \[
   \sigma_p = \sqrt{V^T \Sigma V}
   \]

5. Estimate Parametric VaR:

   \[
   VaR = z \times \sigma_p
   \]

6. Perform risk decomposition using marginal and component VaR.

## Tech Stack

- Python
- NumPy
- Pandas
- SciPy
- yfinance

## Run Project

```bash
pip install -r requirements.txt
python value_at_risk_one.py

