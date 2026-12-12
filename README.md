# US Sector WACC, ROIC & Ex-SBC Free Cash Flow Benchmarks (SEC EDGAR XBRL)

Open, machine-readable nightly benchmarks for **CAPM WACC**, **Operating ROIC**, **ROIC − WACC economic spread**, **SBC-Adjusted Free Cash Flow (ex-SBC)**, and **+100 bp Fed interest-rate / recession resilience** across all 11 US GICS sectors.

- **Live interactive portal & stress-test analyzer:** [wacc-stress.com](https://wacc-stress.com/)
- **Live nightly JSON endpoint (free, no API key):** `https://wacc-stress.com/data/sector-benchmarks.json`
- **Live HTML sector benchmark table:** [wacc-stress.com/sector-wacc.html](https://wacc-stress.com/sector-wacc.html)
- **Full mathematical methodology & equations:** [wacc-stress.com/about.html](https://wacc-stress.com/about.html)
- **Daily RSS 2.0 feed:** [wacc-stress.com/feed.xml](https://wacc-stress.com/feed.xml)

---

## Sample Sector Snapshot (11 US GICS Sectors)

Computed nightly from official **SEC EDGAR US-GAAP XBRL** filings (10-K / 10-Q) and live **10-Year US Treasury (`^TNX`)** yields across S&P 500, Nasdaq-100, S&P 400 Mid-Cap, and S&P 600 Small-Cap equities:

| Sector | Median WACC | Median ROIC | ROIC − WACC | Reported FCF Yield | Ex-SBC FCF Yield | Recession Resilient (+100 bp) |
|---|---:|---:|---:|---:|---:|---:|
| Communication Services | 9.23% | 18.30% | **+9.95 pp** | 4.97% | 4.42% | 61.5% |
| Technology | 10.42% | 15.58% | **+5.92 pp** | 3.78% | **2.71%** | 39.3% |
| Energy | 7.30% | 12.31% | **+5.47 pp** | 6.77% | **6.40%** | 58.1% |
| Financial Services | 8.43% | 12.99% | **+5.12 pp** | 7.03% | 6.75% | 51.5% |
| Consumer Defensive | 6.91% | 12.87% | **+5.01 pp** | 5.35% | 4.97% | 35.8% |
| Healthcare | 8.02% | 12.48% | **+4.43 pp** | 4.00% | 3.46% | 33.7% |
| Consumer Cyclical | 8.79% | 12.04% | **+3.62 pp** | 5.25% | 4.78% | 38.8% |
| Industrials | 9.64% | 12.88% | **+3.43 pp** | 3.77% | 3.52% | 31.9% |
| Basic Materials | 8.81% | 10.09% | **+1.13 pp** | 4.64% | 4.67% | 24.4% |
| Utilities | 6.31% | 5.29% | **−0.99 pp** | −7.18% | −6.77% | 5.3% |
| Real Estate | 7.99% | 3.88% | **−4.20 pp** | 4.44% | 4.25% | 2.0% |

---

## Quick Start (Python)

Fetch the latest nightly JSON snapshot directly into Python / pandas:

```python
import requests

url = "https://wacc-stress.com/data/sector-benchmarks.json"
data = requests.get(url, timeout=10).json()

print(f"Updated: {data['updated_at']} | Companies: {data['total_companies']}")
for s in data["sectors"]:
    print(
        f"{s['sector']:24s} | WACC {s['median_wacc_pct']:5.2f}% "
        f"| ROIC {s['median_roic_pct']:5.2f}% "
        f"| Spread {s['median_roic_wacc_spread_pp']:+6.2f} pp"
    )
```

---

## Methodology Summary

- **CAPM Cost of Equity:** `Ke = Rf (10Y US Treasury ^TNX) + Beta × 5.00% ERP`
- **After-Tax Cost of Debt:** `Kd_net = max(Rf + 1.50%, Interest / Total Debt) × (1 − 0.21)`
- **Operating ROIC:** `EBIT × (1 − 0.21) / (Total Debt + Book Equity − Cash)`
- **Ex-SBC Free Cash Flow:** `Reported FCF (OCF − |CapEx|) − Stock-Based Compensation (SEC XBRL)`
- **Recession & Fed Rate Shock Test:** `-15%` revenue, `-3 pp` net margin, and `+100 bp` interest rate hike — testing whether `ROIC₁ > WACC₁`.

See also:
- [Interest-Rate Sensitive Stocks (+100 bp Fed Shock)](https://wacc-stress.com/interest-rate-sensitive-stocks.html)
- [SBC-Adjusted Free Cash Flow Screener](https://wacc-stress.com/sbc-adjusted-fcf-stocks.html)
- [Whole-Portfolio Damodaran Valuation (`Your Portfolios`)](https://wacc-stress.com/portfolios.html)
- [Compare Alternatives (vs. Finbox, GuruFocus, AlphaSpread)](https://wacc-stress.com/alternatives.html)

---

## License & Disclaimer

Dataset and benchmarks are provided for educational and research purposes only by **wacc-stress.com** (*Kompas projekt d.o.o. za usluge*). Nothing here constitutes financial or investment advice.
