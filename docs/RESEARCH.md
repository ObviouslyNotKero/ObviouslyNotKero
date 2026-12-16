<p align="center">
  <img src="../assets/card-research.svg" width="60%" alt="Research" />
</p>

[← Back to profile](https://github.com/ObviouslyNotKero)

# Research

## LLQAR vs GARCH

**[Code, data and full results](https://github.com/ObviouslyNotKero/LLQARVAR)**

**Question:** does LLQAR, a kernel-weighted quantile regression model from a [2024 paper](https://arxiv.org/abs/2405.06798), forecast Value-at-Risk better than standard GARCH models?

**Why this paper:** it makes no assumption about how returns are distributed, which matters most for volatile assets such as crypto and Tesla.

**Setup**
- One-day-ahead 95% and 99% VaR for Bitcoin, Ethereum, Tesla and the S&P 500.
- A 250-day rolling window, with 2,020 to 3,052 out-of-sample forecasts per asset.
- Compared with historical simulation, normal GARCH and Student-t GARCH.
- Scored with Kupiec and Christoffersen tests and pinball loss.

**Result:** LLQAR did not win.
- Its 99% VaR was breached on 2.6% to 3.5% of days, against a 1% target.
- Both coverage tests rejected it in 8 of 8 cases.
- In the COVID crash it breached 99% VaR on 13.8% of days for the S&P 500 and Tesla, against 3% to 5% for GARCH.

This is a partial replication, since the paper leaves parts of the weighting open to interpretation. I chose the paper, framed the question and directed the tests. The code was written with AI assistance.
