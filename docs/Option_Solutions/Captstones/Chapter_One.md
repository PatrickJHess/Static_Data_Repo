# ***Solution Capstone: Test Your Intuition With A Few Real-World Twists***

# 

# ***Step 1: Useful Functions***

```py
import numpy as np
import pandas as pd

def draw_normals(n_paths: int = 10_000, seed: int = 42) -> np.ndarray:
   return np.random.default_rng(seed).standard_normal(n_paths)


def call_payoff(s_T: np.ndarray, strike: float) -> np.ndarray:
   return np.maximum(s_T - strike, 0.0)


def put_payoff(s_T: np.ndarray, strike: float) -> np.ndarray:
   return np.maximum(strike - s_T, 0.0)


def simulate_terminal_lognormal(
   s0: float, sigma: float, T: float, drift: float, z: np.ndarray
) -> np.ndarray:
   return s0 * np.exp((drift - 0.5 * sigma**2) * T + sigma * np.sqrt(T) * z)


def price_european_call_demo(
   s0: float = 100.0,
   strike: float = 100.0,
   sigma: float = 0.30,
   T: float = 1.0,
   rate: float = 0.05,
   n_paths: int = 10_000,
   seed: int = 2026,
   z: np.ndarray | None = None,
) -> dict:
   z = draw_normals(n_paths=n_paths, seed=seed) if z is None else z
   s_T = simulate_terminal_lognormal(s0=s0, sigma=sigma, T=T, drift=rate, z=z)
   payoff = call_payoff(s_T=s_T, strike=strike)
   pv = float(np.exp(-rate * T) * np.mean(payoff))
   return {
       "s0": s0, "strike": strike, "sigma": sigma, "T": T, "rate": rate,
       "pv": pv, "mean_payoff": float(np.mean(payoff)),
       "prob_itm": float(np.mean(s_T > strike)), "s_T": s_T, "payoff": payoff,
   }


def price_european_put_demo(
   s0: float = 100.0,
   strike: float = 100.0,
   sigma: float = 0.30,
   T: float = 1.0,
   rate: float = 0.05,
   n_paths: int = 10_000,
   seed: int = 2026,
   z: np.ndarray | None = None,
) -> dict:
   z = draw_normals(n_paths=n_paths, seed=seed) if z is None else z
   s_T = simulate_terminal_lognormal(s0=s0, sigma=sigma, T=T, drift=rate, z=z)
   payoff = put_payoff(s_T=s_T, strike=strike)
   pv = float(np.exp(-rate * T) * np.mean(payoff))
   return {
       "s0": s0, "strike": strike, "sigma": sigma, "T": T, "rate": rate,
       "pv": pv, "mean_payoff": float(np.mean(payoff)),
       "prob_itm": float(np.mean(s_T < strike)), "s_T": s_T, "payoff": payoff,
   }

# Shared normal draws across comparisons
z_shared = draw_normals(n_paths=10_000, seed=2026)
```

# ***Step 2: Dividends & Carry (1.0 dividend in 0.5 years)***

```py
# Benchmark Call is 14.33 and Put 9.48

rate = 0.05
div_pv_6m = 1.0 * np.exp(-rate * 0.5)
s0, strike, sigma, T = 100.0 - div_pv_6m, 100.0, 0.30, 1.0

call_sim = price_european_call_demo(
    s0=s0, strike=strike, sigma=sigma, T=T, rate=rate, z=z_shared
)
put_sim = price_european_put_demo(
    s0=s0, strike=strike, sigma=sigma, T=T, rate=rate, z=z_shared
)

print(f'"Call Price Adjusted for Dividend {call_sim['pv']: .3f}')
print(f'"Put Price Adjusted for Dividend {put_sim['pv']: .3f}')

# The effect on financing
# Call - Put Final Payoff
combo_payoff = call_sim['payoff']-put_sim['payoff']
combo_pv=np.exp(-rate*T)*np.mean(combo_payoff)


# Linear payoff (like futures/forwared contract)
linear_benchmark = call_sim["s_T"] - strike
benchmark_pv = benchmark_pv = np.exp(-rate * T) * np.mean(linear_benchmark)

# Display Results
pd.DataFrame(
    {
        "Component / Combination": [
            "Long Call (buy at K)",
            "Short Put (write at K)",
            "Combo: Long Call - Short Put",
            "Straight-Line Payoff (S_T - K)",
        ],
        "Simulated PV": [
            call_sim["pv"],
            -put_sim["pv"],
            combo_pv,
            benchmark_pv,
        ],
        "Mean Ending Payoff": [
            call_sim["mean_payoff"],
            -put_sim["mean_payoff"],
            np.mean(combo_payoff),
            np.mean(linear_benchmark),
        ],
    }
)
```

---

# ***Step 3*** **Dividends & Early Exercise:**

## 

```py
# If the strike and stock price are the same exercise today only returns the dividend.
# If the call price ex dividend is greater than the dividend, don't exercose.
# Adjust stock price for present value of the dividend
# 3.1 expiration in one year

s0=100-np.exp(-rate/52)
T=1
call_sim = price_european_call_demo(
    s0=s0, strike=strike, sigma=sigma, T=T, rate=rate, z=z_shared
)
print(f'Exercie Early {call_sim['pv']<=1}')

# 3.2 expiration in two days
# Stock price  is 120
T=2/365
s0=120-np.exp(-rate/52)
call_sim = price_european_call_demo(
    s0=s0, strike=strike, sigma=sigma, T=T, rate=rate, z=z_shared
)
print(f'Exercie Early {call_sim['pv']<=20}')

```

---

# ***Step 4*** **Early Exercise of a Put**

```py
# Calculate the value of the put to $25 (the exercise value)
s0=85
# 4.1 expiration in three months
T=3/12
put_sim=price_european_put_demo(
    s0=s0, strike=strike, sigma=sigma, T=T, rate=rate, z=z_shared
)
print(f'Exercie Early {put_sim['pv']<=15}')

# expiraton in one year
T=1
put_sim=price_european_put_demo(
    s0=s0, strike=strike, sigma=sigma, T=T, rate=rate, z=z_shared
)
print(f'Exercie Early {put_sim['pv']<=15}')
```

---

# ***Step 5*** **Bull and Bear Spreads**

## 

```py
def _leg_payoff(leg: tuple, s_T: np.ndarray) -> np.ndarray:
    qty, kind, strike = leg
    if kind == "stock":
        return qty * s_T
    if kind == "call":
        return qty * call_payoff(s_T=s_T, strike=strike)
    if kind == "put":
        return qty * put_payoff(s_T=s_T, strike=strike)
    raise ValueError(f"Unsupported leg kind: {kind}")


def evaluate_strategy_demo(
    strategy: list,
    s0: float = 100.0,
    sigma: float = 0.30,
    T: float = 1.0,
    rate: float = 0.05,
    n_paths: int = 10_000,
    seed: int = 2026,
    z: np.ndarray | None = None,
    h: float = 1.0,
) -> dict:
    """Evaluate simulated PV, mean payoff, and finite-difference Delta/Gamma for a strategy list."""
    if z is None:
        z = draw_normals(n_paths=n_paths, seed=seed)

    legs, name = strategy[:-1], strategy[-1]

    def _pv_and_payoff(s0_val: float) -> tuple[float, np.ndarray]:
        s_T = simulate_terminal_lognormal(s0=s0_val, sigma=sigma, T=T, drift=rate, z=z)
        total = np.zeros_like(s_T, dtype=float)
        for leg in legs:
            total += _leg_payoff(leg, s_T)
        pv = float(np.exp(-rate * T) * np.mean(total))
        return pv, total

    pv_base, payoff_base = _pv_and_payoff(s0)
    pv_up, _ = _pv_and_payoff(s0 + h)
    pv_dn, _ = _pv_and_payoff(s0 - h)

    delta = (pv_up - pv_dn) / (2 * h)
    gamma = (pv_up - 2 * pv_base + pv_dn) / (h**2)

    return {
        "strategy": name,
        "pv": pv_base,
        "mean_payoff": float(np.mean(payoff_base)),
        "delta": float(delta),
        "gamma": float(gamma),
        "payoff": payoff_base,
    }

# Define the strategies
bull_call_spread = [(1, "call", 95), (-1, "call", 110), "Bull Call Spread"]
bear_put_spread = [(1, "put", 105), (-1, "put", 90), "Bear Put Spread"]
directional_spreads = [bull_call_spread, bear_put_spread]
# 5.1
# 5.1.a Sigma 20%
sigma=0.2
dir_rows = []
for strat in directional_spreads:
    res = evaluate_strategy_demo(
        strat, s0=100.0, sigma=sigma, T=1.0, rate=0.05, z=z_shared
    )
    dir_rows.append(
        {
            "Strategy": res["strategy"],
            "Strategy PV": res["pv"],
            "Mean Ending Payoff": res["mean_payoff"],
            "Delta": res["delta"],
            "Gamma": res["gamma"],
        }
    )

df_directional = pd.DataFrame(dir_rows).set_index("Strategy")
print(f'Sigma {sigma : .2f} {bull_call_spread[0], bull_call_spread[1]}')
print(f'Sigma {sigma : .2f} {bear_put_spread[0], bear_put_spread[1]}')
display(df_directional.round(4))

# 5.1.b Sigma 40%
dir_rows = []
sigma=0.4
for strat in directional_spreads:
    res = evaluate_strategy_demo(
        strat, s0=100.0, sigma=sigma, T=1.0, rate=0.05, z=z_shared
    )
    dir_rows.append(
        {
            "Strategy": res["strategy"],
            "Strategy PV": res["pv"],
            "Mean Ending Payoff": res["mean_payoff"],
            "Delta": res["delta"],
            "Gamma": res["gamma"],
        }
    )

df_directional = pd.DataFrame(dir_rows).set_index("Strategy")
print(f'Sigma {sigma : .2f} {bull_call_spread[0], bull_call_spread[1]}')
print(f'Sigma {sigma : .2f} {bear_put_spread[0], bear_put_spread[1]}')
display(df_directional.round(4))

# 5.2 Define the strategies
# 5.2.a
bull_call_spread = [(1, "call", 90), (-1, "call", 115), "Bull Call Spread"]
# 5.2.b
bear_put_spread = [(1, "put", 110), (-1, "put", 85), "Bear Put Spread"]
directional_spreads = [bull_call_spread, bear_put_spread]

# Sigma 30%
sigma=0.3
dir_rows = []
for strat in directional_spreads:
    res = evaluate_strategy_demo(
        strat, s0=100.0, sigma=0.30, T=1.0, rate=0.05, z=z_shared
    )
    dir_rows.append(
        {
            "Strategy": res["strategy"],
            "Strategy PV": res["pv"],
            "Mean Ending Payoff": res["mean_payoff"],
            "Delta": res["delta"],
            "Gamma": res["gamma"],
        }
    )

df_directional = pd.DataFrame(dir_rows).set_index("Strategy")
print(f'Sigma {sigma : .2f} {bull_call_spread[0], bull_call_spread[1]}')
print(f'Sigma {sigma : .2f} {bear_put_spread[0], bear_put_spread[1]}')
display(df_directional.round(4))

```

---

# ***Step 6*** **Implied Repo Rate (IRR) & Contract-to-Linear Pricing:**

**6.1 Put–Call Parity & Financing / Carry (Zero Dividends):** With zero dividends, going long a call and short a put at strike $K$ replicates a linear payoff of $S_T - K$ at expiration, linked by put–call parity:

$$C_0 - P_0 = S_0 - K e^{-rT}$$

Using the simulated stock valuation of around $99.973$ (or comparing a cash outlay around $99.73$ against a terminal value of $105.099$ in one year), a $5.099$ terminal gain discounted at $r = 0.05$ over one year has a present value of $5.099 \times e^{-0.05} \approx 4.85$.

**6.2 Linearizing Delta Hedging for Implied Repo (IRR):** Over a short time step, linearizing a delta-hedged option position links the hedged change in option value to the implied repo rate ($\text{IRR}$). For a call the linarization is:

$$\Delta C_t - \Delta_t \,\Delta S_t \approx C_t \cdot \text{IRR} \cdot \Delta t$$

Subtracting the delta hedge $-\Delta_t \,\Delta S_t$ removes first-order stock price risk locally so the remaining return on the position reflects financing/repo carry. As the stock price moves, call delta rises toward $+1.0$ (while put delta approaches $0$ as spot rises and $-1.0$ as spot falls), meaning the hedge ratio updates dynamically.

**6.3 From Local Linearization to Black–Scholes:** The $\text{IRR}$ linearization captures local financing and first-order delta exposure, not full option curvature. Valuing the full non-linear payoff profile brings us to the Black–Scholes model in the next chapter.