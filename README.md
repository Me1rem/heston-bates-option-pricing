# Stochastic Modeling & Derivatives Pricing: Heston & Bates Models

![License](https://img.shields.io/badge/License-MIT-yellow.svg)
![Python](https://img.shields.io/badge/python-3.8+-blue.svg)
![SciPy](https://img.shields.io/badge/SciPy-1.10+-8CAAE6.svg)
![NumPy](https://img.shields.io/badge/NumPy-1.24+-013243.svg)

##  Project Overview

This project presents a comprehensive implementation of advanced stochastic volatility models for pricing exotic derivatives. It calibrates the **Heston Model** and **Bates Model (Heston with jumps)** to market option data using Fourier transform methods and prices OTC derivatives, including an Asian option and a 70-day put option.

### Project Components

#### Step 1: Heston Model Calibration & Asian Option Pricing

* Calibrated the Heston stochastic volatility model to 15-day options
* Implemented:

  * Lewis (2001) Fourier Pricing Formula
  * Carr-Madan (1999) Fourier Pricing Formula
* Priced a 20-day ATM Asian Call Option using Monte Carlo simulation
* Applied a 4% bank fee to determine the client quote

#### Step 2: Bates Model with Jumps & Put Option Pricing

* Extended the Heston model with lognormal jumps
* Calibrated the 8-parameter Bates model to 60-day options
* Priced a 70-day 95% moneyness put option on SM Energy Company

#### Step 3: Euribor Term Structure & CIR Model

* Constructed and interpolated the Euribor term structure using cubic splines
* Calibrated the CIR interest rate model
* Simulated future short-rate dynamics

---

##  Key Stochastic Modeling Concepts

### 1. Heston Stochastic Volatility Model

The Heston model allows volatility to evolve stochastically, capturing the volatility smile observed in option markets.

#### Parameters

| Parameter | Description                                   |
| --------- | --------------------------------------------- |
| κ (kappa) | Speed of mean reversion                       |
| θ (theta) | Long-run variance level                       |
| σ (sigma) | Volatility of variance (vol-of-vol)           |
| ρ (rho)   | Correlation between stock and variance shocks |
| v₀ (v0)   | Initial variance                              |

#### Calibration Results (Lewis Method)

| Parameter | Value   | Interpretation             |
| --------- | ------- | -------------------------- |
| κ (kappa) | 0.7947  | Moderate mean reversion    |
| θ (theta) | 0.0010  | Very low long-run variance |
| σ (sigma) | 1.3484  | High vol-of-vol            |
| ρ (rho)   | -0.8693 | Strong leverage effect     |
| v₀ (v0)   | 0.1053  | Initial variance           |
| MSE       | 0.2461  | Good fit                   |

---

### 2. Bates Model (Heston with Jumps)

The Bates model augments the Heston framework with lognormal jumps to capture sudden price movements.

#### Additional Parameters

| Parameter | Description           |
| --------- | --------------------- |
| λj        | Annual jump intensity |
| μj        | Mean jump size        |
| δj        | Jump size volatility  |

#### Calibration Results

| Parameter | Value  | Interpretation             |
| --------- | ------ | -------------------------- |
| κ         | 2.0344 | Faster mean reversion      |
| θ         | 0.1838 | Higher long-run variance   |
| σ         | 0.4463 | Lower vol-of-vol           |
| ρ         | 0.2889 | Positive correlation       |
| v₀        | 0.0010 | Low initial variance       |
| λj        | 0.7113 | ~71% jump probability/year |
| μj        | 0.3131 | Positive average jump      |
| δj        | 0.0703 | Moderate jump volatility   |
| MSE       | 1.3679 | Reasonable fit             |

---

### 3. Fourier Pricing Methods

| Method            | Key Feature                                | MSE    |
| ----------------- | ------------------------------------------ | ------ |
| Lewis (2001)      | Direct characteristic-function integration | 0.2461 |
| Carr-Madan (1999) | FFT-friendly pricing framework             | 0.2462 |

Both approaches produced nearly identical calibration results, validating the implementation.

---

### 4. CIR Interest Rate Model

#### Calibration Results

| Parameter | Value   |
| --------- | ------- |
| κ (kappa) | 1.9999  |
| θ (theta) | 0.0420  |
| σ (sigma) | 0.1500  |
| r₀ (r0)   | 0.0039  |
| MSE       | ~0.0000 |

The CIR model achieved a near-perfect fit to the Euribor term structure.

---

##  Option Pricing Results

### Asian Call Option (20-Day ATM)

| Item                    | Value              |
| ----------------------- | ------------------ |
| Current Stock Price     | $232.90            |
| Strike Price            | $232.90            |
| Maturity                | 20 Trading Days    |
| Model                   | Heston (Lewis)     |
| Fair Value              | $4.7630            |
| Standard Error          | $0.0185            |
| 95% Confidence Interval | [$4.7268, $4.7992] |
| 4% Bank Fee             | $0.1905            |
| Client Price            | **$4.9535**        |

### 70-Day Put Option (95% Moneyness)

| Item                | Value           |
| ------------------- | --------------- |
| Current Stock Price | $232.90         |
| Strike Price        | $221.255        |
| Maturity            | 70 Trading Days |
| Model               | Bates           |
| Fair Value          | $9.6646         |
| Optional 4% Fee     | $0.3866         |
| Client Price        | **$10.0512**    |

---

##  Euribor Term Structure

| Maturity  | Euribor Rate | CIR Fitted Rate | Error   |
| --------- | ------------ | --------------- | ------- |
| 1 Week    | 0.648%       | 0.467%          | -0.181% |
| 1 Month   | 0.679%       | 0.537%          | -0.114% |
| 3 Months  | 1.173%       | 1.204%          | +0.031% |
| 6 Months  | 1.809%       | 1.793%          | -0.016% |
| 12 Months | 2.556%       | 2.463%          | -0.093% |

---

## 🛠️ Technologies & Libraries

| Category            | Libraries       |
| ------------------- | --------------- |
| Numerical Computing | NumPy, SciPy    |
| Optimization        | scipy.optimize  |
| Integration         | scipy.integrate |
| Data Analysis       | Pandas          |
| Visualization       | Matplotlib      |
| Interpolation       | CubicSpline     |

---

## 📐 Mathematical Framework

### Heston Characteristic Function

```math
\phi(u)=\exp(C(u,T)+D(u,T)v_0+iu\ln S_0)
```

### Lewis Call Price Formula

```math
C(S_0,K,T,r)=S_0-e^{-rT}\sqrt{S_0K}
\cdot
\frac{1}{\pi}
\int_0^\infty
\frac{
\Re
\left[
e^{iu\ln(S_0/K)}
\phi(u-i/2)
\right]
}
{u^2+1/4}
du
```

### Carr-Madan Formula

```math
C(S_0,K,T,r)=
\frac{e^{-\alpha\ln K}}{\pi}
\int_0^\infty
\Re
\left[
e^{-iu\ln K}\psi(u)
\right]
du
```

### CIR Bond Price

```math
P(0,T)=A(T)e^{-B(T)r_0}
```

---

##  How to Run

### Installation

```bash
pip install numpy pandas scipy matplotlib openpyxl
```

### Data Requirements

Place the file below in the project directory:

```text
MScFE 622_Stochastic Modeling_GWP1_Option data.xlsx
```

Required columns:

```text
Days to maturity
Strike
Price
Type
```

### Execute

```bash
jupyter notebook
```

Run all notebook cells sequentially.

---

## 📁 Project Structure

```text
MScFE_622_Stochastic_Modeling_GWP1/
│
├── SM-GWP1.ipynb
├── MScFE 622_Stochastic Modeling_GWP1_Option data.xlsx
├── README.md
└── requirements.txt
```

---

##  Quantitative Research Highlights

* Calibrated the Heston stochastic volatility model using Lewis and Carr-Madan Fourier pricing methods
* Implemented the Bates jump-diffusion model with 8 calibrated parameters
* Priced exotic derivatives using Monte Carlo simulation
* Applied characteristic-function-based Fourier pricing techniques
* Built and calibrated a CIR interest rate model to market Euribor data
* Simulated 100,000 Heston paths using a Full-Truncation Euler scheme
* Performed calibration diagnostics, convergence checks, and parameter sensitivity analysis
* Applied risk-neutral valuation principles for derivative pricing

---

##  Key Takeaways

* Different Fourier pricing approaches converge to nearly identical calibration results.
* Jump processes improve the ability to capture market option prices.
* Parameter estimates vary across maturities and market regimes.
* Confidence intervals are critical when reporting Monte Carlo prices.
* Interest-rate models should be calibrated consistently with observed yield curves.

---

##  Visualizations

The notebook generates:

* Market vs Model Prices (Lewis Calibration)
* Market vs Model Prices (Carr-Madan Calibration)
* Pricing Error by Strike
* Euribor Yield Curve
* CIR Model Fit
* Interest Rate Simulations

---

##  Future Improvements

### Model Extensions

* Bayesian/MCMC Calibration
* Local Volatility Models
* Multi-Factor Stochastic Volatility Models

### Numerical Improvements

* Adaptive Integration Techniques
* Control Variates
* GPU-Accelerated Monte Carlo Simulation

### Data Enhancements

* Additional Option Maturities
* Dividend Yield Modeling
* Market Microstructure Adjustments

---

## 📝 License

Distributed under the MIT License.

---

