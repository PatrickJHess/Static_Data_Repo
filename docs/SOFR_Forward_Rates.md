## 📐 Isolating the Financing Advantage

Before we can measure the frictions and prime broker premiums that create our no-arbitrage band, we need a clean baseline. In modern markets, the baseline for the theoretical risk-free rate ($r$) is SOFR—the Secured Overnight Financing Rate that applies to fully collateralized lending.

Although SOFR tends to be sticky, it does fluctuate day to day. To lock in our baseline for a forward-looking trade, we'll use the three-month SOFR futures contract highlighted in Chapter One (Data Infrastructure to Market Mechanics).

>⚠️ Heads up: As we just established, the actual rate of finance for an S&P 500 arbitrageur will differ from SOFR. The actual funding rate baked into the equities futures contract is called the implied repo rate. We must calculate the "clean" SOFR baseline first so that we can compare it against the S&P 500's implied repo rate to measure the exact size of the real-world friction.

#### What SOFR rate do we need?
In order to calculate the future value at any payment date $t$, we need the forward rate from $t$ until the expiration date $T$. These calculations are extracted from the 3-Month SOFR futures contract with an expiration date matching the S&P 500 E-mini contract.

>⚠️ Heads up: The 3-Month SOFR contract month is actually the quarter before the expiration month. A future chapter of this Volume offers a more detailed description of why, but for now, it's sufficient just to be aware of the plumbing quirk.

Before the contract reference period (roughly three months before the final day of trading), the forward rate for the accrued SOFR equals 100 less the settlement price. We'll account for this in our code with a Pandas mask—keep an eye out for this as a practical example of how masks are used.


**The Math Problem:** Once we are inside that 3-month reference window, the futures settlement price becomes a blend. It embeds the history of the SOFR rate that has already happened, plus the forward rate for the days remaining.

For our calculations, we only want the future. Therefore, we have to strip out the historical rates. We can infer the necessary adjustment by noting that the total rate is just the historical rate multiplied by the forward rate.

Imagine a 90-day contract settling at 5%. If we are 30 days into the contract and the actual rate has been 4%, the market must be pricing the remaining 60 days at 5.5% to make the math work:

$$1.008969=\large\frac{1.05^{\frac{90}{360}}}{1.04^{\frac{30}{360}}}$$

$$1.05504 =  1.008969^{\frac{360}{60}}$$

The same idea is applied to the forward for June SOFR contract:

$$1 + R^{futures}_{t+n} \times \frac{T-t}{360} = \left(1 + R^{actual}_{t+n} \times \frac{n}{360}\right) \times \left(1 + R^{forward}_{t+n} \times \frac{T-t-n}{360}\right)$$

Where:

*  $t$ is the start of the calculation period,
*  $T$ is the end of the calculation period,
*  $t+n$ is the current time,
*  $R^{futures}_{t+n}$ is the accrued SOFR implied by the futures price,
*  $R^{actual}_{t+n}$ is the realized accrued SOFR between $t$ and $t+n$,
*  $R^{forward}_{t+n}$ is the forward SOFR rate implied by the futures at $t+n$.

Life is made easier by calculating the realized accrued SOFR with the ratio of the SOFR Index at $t+n$ and $t$:

$$1 + R^{actual}_{t+n} \times \frac{n}{360} = \frac{\text{SOFR Index}_{t+n}}{\text{SOFR Index}_{t}}$$

By substituting this index ratio into our first equation, we can rearrange the algebra to solve purely for the forward SOFR rate:

$$R^{forward}_{t+n} = \left( \left(1 + R^{futures}_{t+n} \times \frac{T-t}{360}\right) \times \frac{\text{SOFR Index}_{t}}{\text{SOFR Index}_{t+n}} - 1 \right) \times \frac{360}{T-t-n}$$

We will use this exact formula in our code to infer forward rates from the SOFR futures contract for any day in the reference period ($n\geq0$). Before the reference period and on the first day ($n\leq0$), the forward rate is the rate implied by the futures contracts:

$$R^{forward}_{t+n} = \frac{100 - \text{Settlement}_{t+n}}{100}$$
