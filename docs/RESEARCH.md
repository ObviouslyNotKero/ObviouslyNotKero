<p align="center">
  <img src="../assets/card-research.svg" width="60%" alt="Research" />
</p>

[← Back to profile](https://github.com/ObviouslyNotKero)

# Research

## Bank deposit outflows

**[Code, data and full results](https://github.com/ObviouslyNotKero/LLQARVAR/tree/main/deposits)**

**Question:** given how a US bank's deposits moved last quarter, how much could it lose next quarter in a 1-in-100 case?

**Why this problem:** LLQAR learns from similar past cases. Daily VaR gave it too few of them after a large move. Bank filings give it thousands.

**Setup**
- Public FDIC filings from 1992 to 2026, with mergers and branch sales removed.
- Tested on 202,357 bank-quarters from 2016 to 2026, using models fitted on earlier quarters only.
- Compared with a fixed level, straight and V-shaped lines, a table of past growth, volatility scaling and LightGBM.

![Worst 1% outflow against last quarter's growth](https://raw.githubusercontent.com/ObviouslyNotKero/LLQARVAR/main/deposits/figures/u_shape.png)

**Result:** the risk is U-shaped. Banks that just shrank fast and banks that just grew fast both face much larger worst-case losses than stable ones.
- LLQAR's 99% pinball loss was 20.1% below one fixed level and 16.8% below a straight line.
- A simple table came within 0.5%, so the finding is the shape more than the model.
- It would not have caught 2023. First Republic lost 40.8% of its deposits and the model's worst case was 9.9%.

**Next:** a [forecast for 2026 Q4](https://github.com/ObviouslyNotKero/LLQARVAR/blob/main/deposits/README.md#live-forecast-for-2026-q4) was published before the quarter ended, with the scoring rules fixed in advance.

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
