# Multi-Ticker Daily Price Dataset

## Overview
This repository contains `temp.csv`, a wide-format daily equity dataset covering Samsung Electronics (KRX:005930), Apple (NASDAQ:AAPL), and NVIDIA (NASDAQ:NVDA). Each trading day supplies the core OHLCV fields (close, high, low, open, and volume) for all three tickers, enabling side-by-side comparison or cross-market analysis.

* **Tickers included**
  * `005930.KS` – Samsung Electronics Co., Ltd. listed on the Korea Exchange
  * `AAPL` – Apple Inc. listed on the NASDAQ
  * `NVDA` – NVIDIA Corporation listed on the NASDAQ
* **Price currencies** – Values appear in the native trading currencies (South Korean won for `005930.KS`, U.S. dollars for `AAPL` and `NVDA`).

## Coverage
* **Calendar span** – 16 October 2023 through 10 October 2025
* **Trading days captured** – 516 rows

## Column layout
The CSV stores one row per trading day with grouped columns for each ticker:

| Metric | `005930.KS` column | `AAPL` column | `NVDA` column |
| --- | --- | --- | --- |
| Close | `Close_005930.KS` | `Close_AAPL` | `Close_NVDA` |
| High | `High_005930.KS` | `High_AAPL` | `High_NVDA` |
| Low | `Low_005930.KS` | `Low_AAPL` | `Low_NVDA` |
| Open | `Open_005930.KS` | `Open_AAPL` | `Open_NVDA` |
| Volume | `Volume_005930.KS` | `Volume_AAPL` | `Volume_NVDA` |

## Summary statistics
The table below aggregates the minimum, average, and maximum values observed for each metric, along with the count of missing entries (blank cells) per series.

### Samsung Electronics (`005930.KS`)
| Metric | Min | Average | Max | Missing |
| --- | --- | --- | --- | --- |
| Close | 48,968.97 | 66,471.53 | 94,400.00 | 34 |
| High | 50,784.92 | 67,202.08 | 94,500.00 | 34 |
| Low | 48,968.97 | 65,822.65 | 92,700.00 | 34 |
| Open | 49,263.38 | 66,509.00 | 94,000.00 | 34 |
| Volume | 2,957,915.00 | 19,481,204.69 | 57,691,266.00 | 34 |

### Apple (`AAPL`)
| Metric | Min | Average | Max | Missing |
| --- | --- | --- | --- | --- |
| Close | 163.82 | 209.52 | 258.10 | 17 |
| High | 165.21 | 211.47 | 259.24 | 17 |
| Low | 162.91 | 207.33 | 256.72 | 17 |
| Open | 164.17 | 209.29 | 257.99 | 17 |
| Volume | 23,234,700.00 | 56,558,297.39 | 318,679,900.00 | 17 |

### NVIDIA (`NVDA`)
| Metric | Min | Average | Max | Missing |
| --- | --- | --- | --- | --- |
| Close | 40.30 | 115.60 | 192.57 | 17 |
| High | 40.85 | 117.54 | 195.62 | 17 |
| Low | 39.21 | 113.41 | 191.06 | 17 |
| Open | 40.43 | 115.59 | 193.51 | 17 |
| Volume | 105,157,000.00 | 325,122,504.81 | 1,142,269,000.00 | 17 |

## Sample rows
The first three trading days illustrate the CSV structure (values shown exactly as stored):

| Date | Close (005930.KS) | Close (AAPL) | Close (NVDA) | High (005930.KS) | High (AAPL) | High (NVDA) | Low (005930.KS) | Low (AAPL) | Low (NVDA) | Volume (005930.KS) | Volume (AAPL) | Volume (NVDA) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 2023-10-16 | 64781.671875 | 176.98641967773438 | 46.06785202026367 | 65936.76855033432 | 177.34292828713865 | 46.197772707429415 | 64300.3815936107 | 174.79784999846225 | 44.88554631741198 | 12599299.0 | 52517000.0 | 375099000.0 |
| 2023-10-17 | 66803.078125 | 175.43167114257812 | 43.9121208190918 | 67284.36831322046 | 176.6893566043469 | 44.72764209675683 | 64877.91737211816 | 173.10447478206885 | 42.45497937899436 | 17299253.0 | 57549400.0 | 812333000.0 |
| 2023-10-18 | 67861.9140625 | 174.13433837890625 | 42.171142578125 | 67861.9140625 | 175.85746571988707 | 43.19354257835518 | 66225.5274822695 | 173.41142365141627 | 41.80036274107 | 16493184.0 | 54764400.0 | 627294000.0 |

## Working with the data
1. Load the CSV with your preferred data tool (Python, R, spreadsheets, etc.). The multi-level header can be flattened by combining the metric and ticker name (e.g., `Close_AAPL`).
2. Filter or reshape the dataset as needed for comparative analysis or visualization.
3. Pay attention to the documented missing values when calculating indicators or back-tests.
