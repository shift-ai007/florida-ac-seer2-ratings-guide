# Florida AC SEER2 Ratings Guide

> A complete guide to the new SEER2 efficiency rating system for air conditioning — written for Florida homeowners making smart cooling decisions.

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

## Why This Guide Exists

In January 2023, the U.S. Department of Energy introduced **SEER2** — a new testing standard that replaced the original SEER (Seasonal Energy Efficiency Ratio) method that had been in use since 1992. The change affects every residential air conditioning unit sold in the United States.

For Florida homeowners, this matters more than anywhere else. We run our AC systems 8–10 months per year, and even small differences in efficiency translate into hundreds of dollars on annual energy bills.

This repository breaks down what SEER2 means, how the numbers translate from old SEER ratings, and what efficiency level actually makes sense for different South Florida homes.

**Professional AC installation and SEER2 guidance in South Florida: [AC Repair Today](https://ac-repair.today) — Licensed FL Contractor CAC1824118**

---

## What Changed: SEER vs. SEER2

| Factor | SEER (Old) | SEER2 (Current) |
|--------|-----------|-----------------|
| Test procedure | AHRI 210/240 | AHRI 210/240-2023 |
| External static pressure | 0.1" WC | 0.5" WC |
| Duct system simulation | Idealized | Realistic field conditions |
| Effective date | 1992 | January 1, 2023 |

The key difference: SEER2 tests units against **realistic duct resistance** (0.5 inches of water column) rather than the near-zero resistance used in SEER testing. This means SEER2 numbers are always lower than their SEER equivalents for the same physical unit.

## SEER to SEER2 Conversion

A unit rated at 16 SEER under the old standard tests at roughly 15.2 SEER2 under the new one. The approximate conversion:

```
SEER2 ≈ SEER × 0.95
```

### Common Conversions

| Old SEER | Approximate SEER2 | Category |
|----------|-------------------|----------|
| 14 | 13.4 | Minimum (old standard) |
| 15 | 14.3 | Florida minimum (current) |
| 16 | 15.2 | Mid-efficiency |
| 18 | 17.1 | High-efficiency |
| 20 | 19.0 | Premium |
| 22+ | 20.9+ | Ultra-premium / variable-speed |

> **Note**: The conversion factor varies slightly by manufacturer and unit type. Check the AHRI directory for exact certified ratings.

## Florida-Specific Minimum Requirements

Florida falls in the DOE's **Southeast region** (also called the "South" region). The current minimums:

### Split Systems (Most Homes)

| Cooling Capacity | Minimum SEER2 | Minimum EER2 |
|-----------------|---------------|--------------|
| Under 45,000 BTU | 15.0 | 11.7 |
| 45,000+ BTU | 14.3 | 11.7 |

### Single-Package Units

| Type | Minimum SEER2 |
|------|---------------|
| Package AC | 14.3 |
| Package heat pump | 14.3 |

**Key point**: Florida's minimum is higher than the national floor. A unit that's legal to sell in Wisconsin may not meet Florida code.

## What SEER2 Rating Should You Choose?

The right efficiency level depends on your specific situation. Here's a framework:

### 15.0–15.2 SEER2 (Budget Option)

- Meets Florida minimum, lowest upfront cost
- Best for: investment properties, small homes under 1,200 sq ft, tight budgets
- Typical annual cooling cost for 2,000 sq ft home: ~$1,800–$2,100

### 16–17 SEER2 (Sweet Spot)

- 10–15% lower energy bills vs. minimum
- Two-stage compressor common at this tier
- Best for: most South Florida homes, good balance of cost and savings
- Typical annual cooling cost for 2,000 sq ft home: ~$1,500–$1,800

### 18–20 SEER2 (High Efficiency)

- 20–30% lower energy bills vs. minimum
- Variable-speed compressor, better humidity control
- Best for: larger homes, high usage, homeowners staying 7+ years
- Typical annual cooling cost for 2,000 sq ft home: ~$1,200–$1,500

### 20+ SEER2 (Premium)

- Maximum efficiency available
- Inverter-driven variable-speed, precise temperature and humidity control
- Best for: large homes 3,000+ sq ft, extreme comfort priority, utility rebate stacking
- Typical annual cooling cost for 2,000 sq ft home: ~$1,000–$1,200

> These estimates assume average FPL rates and a 2,000 sq ft concrete block home — the most common construction in South Florida.

## Payback Calculator

Use this formula to estimate how long a higher-efficiency unit takes to pay for itself:

```
Payback (years) = (Cost of higher SEER2 unit - Cost of base unit) / Annual energy savings
```

### Example

- Base unit (15.0 SEER2): $5,500 installed
- Upgrade (17.0 SEER2): $7,200 installed
- Annual savings: ~$350
- **Payback: 4.9 years**

In South Florida, where AC runs year-round, the payback period is shorter than the national average. A system that takes 8 years to pay back in Ohio may pay back in 5 years here.

## Documentation

| Document | Description |
|----------|-------------|
| [docs/seer2-vs-eer2.md](docs/seer2-vs-eer2.md) | Detailed comparison of SEER2 and EER2 ratings |
| [docs/florida-rebates.md](docs/florida-rebates.md) | Current Florida utility rebates for high-efficiency AC |
| [docs/sizing-and-efficiency.md](docs/sizing-and-efficiency.md) | How proper sizing affects your actual efficiency |

## Contributing

Found outdated information or have data to add? Open an issue or submit a pull request. This guide aims to stay current with DOE regulations and Florida-specific requirements.

## License

MIT License — see [LICENSE](LICENSE) for details.

---

*Need help choosing the right SEER2 rating for your home? [AC Repair Today](https://ac-repair.today/services/ac-installation/) provides free efficiency consultations for South Florida homeowners. FL License CAC1824118.*
