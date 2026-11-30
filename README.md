# PLFS Employment & Unemployment Analysis (India and West Bengal, 2025)

Analysis of the Periodic Labour Force Survey (PLFS) 2025 unit-level data to measure employment and unemployment in India, with a focus on West Bengal.

## Questions
1. What were the labour force participation rate (LFPR), worker-population ratio (WPR) and unemployment rate (UR) in India and West Bengal in 2025?
2. How do these indicators differ by gender, sector (rural/urban), age group and education level?

## Data
- **Source:** National Statistics Office (MoSPI), PLFS Calendar Year 2025, catalog 284 on [microdata.gov.in](https://microdata.gov.in).
- **File used:** person-level first-visit data (`CPERV1`), 1,148,634 records, of which 50,371 are from West Bengal.
- The raw data is **not included** in this repository. Download it from the source above (Get Microdata, Data in CSV) and place the CSV files in a folder named `Raw files`.

## Method
- **Tool:** Python (pandas, matplotlib).
- **Indicator basis:** Current Weekly Status (CWS), persons aged 15 and above.
- **Classification (from Schedule 10.4, Block 6 codes):**
  - Employed: 11, 12, 21, 31, 41, 42, 51, 61, 62, 71, 72
  - Unemployed: 81, 82
  - Outside the labour force: 91-95, 97
  - Code 98 (1,089 adults, about 0.1%) is left out; code 99 is children aged 0-4.
- **Weights:** every estimate uses the survey multiplier (`MULT / 100`).
- **Formulas:**
  - LFPR = (employed + unemployed) / population aged 15+
  - WPR = employed / population aged 15+
  - UR = unemployed / (employed + unemployed)
- **Validation:** the all-India results (LFPR 55.8, WPR 52.9, UR 5.3) are in line with MoSPI's published CWS estimates for 2025.

## Key findings
| Indicator (age 15+, CWS) | India | West Bengal |
|---|---|---|
| LFPR | 55.8% | 57.8% |
| WPR | 52.9% | 55.5% |
| Unemployment rate | 5.3% | 3.9% |

1. **Youth unemployment is the main problem.** Unemployment among 15-29 year-olds was 15.0% in India and 12.4% in West Bengal, against 0.2-2.3% for older age groups.
2. **Unemployment rises with education.** In West Bengal it goes from 2.1% (not literate) to 3.6% (secondary), 7.6% (higher secondary) and 10.9% (graduate and above). The all-India pattern is the same (graduates: 14.4%).
3. **The gender gap is in participation, not unemployment.** Female LFPR was 34.3% in India (35.1% in West Bengal) against 77.9% (82.0%) for men, but unemployment rates for men and women are almost equal.
4. **Urban unemployment is higher than rural:** 6.8% vs 4.6% in India, 4.8% vs 3.6% in West Bengal.

### Charts
![Unemployment by education](charts/ur_by_education.png)
![Unemployment by age](charts/ur_by_age.png)
![LFPR by gender](charts/lfpr_by_gender.png)
![Unemployment rural vs urban](charts/ur_by_sector.png)

## Implications
- Unemployment is concentrated among young people and graduates, while older workers and people with little schooling show very low unemployment. This points to a gap between education and the jobs available, though this analysis cannot show why.
- Women's labour force participation is far lower than men's in both India and West Bengal, so the unemployment rate alone understates how many women are outside paid work.
- West Bengal has higher participation and lower unemployment than the national average, but the youth and graduate pattern is the same.

## Limitations
- These are descriptive patterns and associations, not causal explanations.
- Some West Bengal subgroups are small. For example, only 237 sampled people hold a diploma/certificate, so that group's estimates are not reported as findings. Very low rates for ages 60+ should be read as "very low" rather than exact.
- The figures use first-visit data and the CWS definition. MoSPI's headline annual figures (for example LFPR 59.3%) use a different definition (usual status), so they are not comparable with these numbers.
- State-level estimates here are my own calculations and are not official MoSPI statistics.

## How to run
1. Download the CSV files (see Data) into `Raw files/`.
2. `pip install pandas matplotlib`
3. Open `plfs_analysis.ipynb` and run all cells.

## Repository structure
```
├── plfs_analysis.ipynb
├── charts/
└── README.md
```
