# Interest Rate Swap xVA Modelling Using the Vasicek Short-Rate Model

## Project Overview

This project demonstrates the modelling and valuation of an Interest Rate Swap (IRS) using the **Vasicek One-Factor Short-Rate Model** and Monte Carlo simulation, with a focus on Counterparty Credit Risk and valuation adjustments (xVA).

The model simulates future interest rate scenarios, estimates derivative exposure profiles and calculates key valuation adjustments, including Credit Valuation Adjustment (CVA), Debit Valuation Adjustment (DVA), Bilateral Credit Valuation Adjustment (BCVA) and Funding Cost Adjustment (FCA).

The project is implemented in Python and demonstrates the application of quantitative finance concepts in derivative valuation and counterparty risk modelling.

## Project Objectives

- Implement the Vasicek short-rate model to simulate future interest rate paths.
- Value a fixed-for-floating interest rate swap under simulated interest rate scenarios.
- Estimate Expected Exposure (EE), Expected Negative Exposure (ENE) and Potential Future Exposure (PFE).
- Derive simplified default probabilities from Credit Default Swap (CDS) spreads.
- Calculate CVA, DVA, BCVA and FCA.
- Understand the relationship between market risk, counterparty credit risk and derivative valuation.

## Methodology

The project follows these modelling stages:

1. **Market Data Preparation:** Load and examine the initial discount factor curve and CDS spread curves for the bank and counterparty.
2. **Vasicek Interest Rate Modelling:** Implement the mean-reverting Vasicek stochastic process and generate 1,000 interest rate paths over a 10-year horizon using Monte Carlo simulation.
3. **Zero-Coupon Bond Pricing:** Calculate theoretical discount factors using the analytical Vasicek bond pricing formula.
4. **Interest Rate Swap Valuation:** Calculate future swap values using simulated interest rates and pathwise discount factors.
5. **Exposure Modelling:** Calculate EE, ENE and 95th-percentile PFE across the simulation horizon.
6. **Credit Risk Modelling:** Convert CDS spreads into simplified implied hazard rates, survival probabilities and marginal default probabilities.
7. **Valuation Adjustments:** Estimate CVA, DVA, BCVA and FCA using exposure profiles, discount factors, default probabilities and recovery assumptions.

## Model Parameters and Assumptions

| Parameter | Value |
|---|---:|
| Initial short rate | 5.00% |
| Mean-reversion speed | 0.50 |
| Long-run mean rate | 5.00% |
| Short-rate volatility | 2.00% |
| Swap notional | USD 1,000,000 |
| Swap maturity | 10 years |
| Payment frequency | Quarterly |
| Monte Carlo simulations | 1,000 |
| Time steps | 40 |
| Bank recovery rate | 60% |
| Counterparty recovery rate | 45% |
| Funding spread | 50 basis points |

The Vasicek model parameters, recovery assumptions and funding spread are illustrative assumptions and are not calibrated to market data.

## Key Results

The model produces the following valuation adjustments:

| Valuation Adjustment | Result (USD) |
|---|---:|
| Credit Valuation Adjustment (CVA) | 651.44 |
| Debit Valuation Adjustment (DVA) | 624.90 |
| Bilateral Credit Valuation Adjustment (BCVA) | 26.55 |
| Funding Cost Adjustment (FCA) | 504.58 |

**BCVA = CVA − DVA**

These results illustrate the estimated impact of counterparty credit risk, own-default risk and funding costs on the interest rate swap under the assumptions implemented in the model.

## Technologies and Libraries

- Python
- NumPy
- Pandas
- Matplotlib
- Jupyter Notebook / Google Colab

## Repository Structure

```text
Interest-Rate-Swap-xVA-Modelling-Using-Vasicek-Model/
│
├── Interest_Rate_Swap_xVA_Modelling_Vasicek_Model.ipynb
├── TS.csv
├── CDS.csv
└── README.md
```

### Input Datasets

- **TS.csv:** Initial market discount factor curve.
- **CDS.csv:** CDS spread curves for the bank and counterparty.

Both CSV files are required to execute the notebook.

## How to Run the Project

The notebook can be executed using Google Colab or a local Jupyter Notebook environment.

1. Clone or download this repository.
2. Open the `.ipynb` notebook in Google Colab or Jupyter Notebook.
3. Ensure that `TS.csv` and `CDS.csv` are available in the working environment.
4. If using Google Colab, upload both CSV files when prompted by the notebook.
5. Restart the runtime and execute all cells sequentially.

Install the required libraries if they are not already available:

```bash
pip install numpy pandas matplotlib
```

## Model Limitations and Future Enhancements

This project is an educational implementation of fundamental xVA modelling concepts and incorporates several simplifying assumptions:

- Vasicek model parameters are assumed rather than calibrated to market data.
- The model uses a single-factor framework with constant mean-reversion and volatility parameters.
- The initial par swap rate is derived from the supplied market discount curve, while future discount factors are generated using assumed, uncalibrated Vasicek parameters.
- Default probabilities are estimated using a simplified CDS spread-to-hazard-rate approximation rather than a full CDS curve bootstrap.
- Constant recovery rates and funding spreads are assumed.
- Collateral agreements, margin requirements and close-out netting are not explicitly modelled.
- Wrong-way risk and default dependence between the bank and counterparty are not explicitly modelled.
- FCA is calculated using absolute Expected Negative Exposure as a simplified funding requirement proxy and does not represent a comprehensive Funding Valuation Adjustment.
- The finite number of Monte Carlo simulations may affect exposure estimates, particularly PFE.

Potential enhancements include market calibration of interest rate models, more sophisticated credit-risk modelling, collateral and netting considerations, wrong-way risk analysis, and sensitivity and convergence testing.

## Disclaimer

This project is developed for educational and portfolio demonstration purposes. The results are based on illustrative assumptions and simplified modelling methodologies. They should not be interpreted as production-grade valuations or used for actual trading, risk management or financial decision-making.

## Author

**Shubham Gije**

FRM Part I & Part II Passed

GitHub: [github.com/ShubhamGije](https://github.com/ShubhamGije)
