# ECON 438 Project 2: Is it still the economy?
**Consumer sentiment and presidential approval across three eras, 1978–2025**

Hassaan Tayyab, Muhammad Taha Sarfraz, Muhammad Taha Naeem. Time-series module, Lectures 11–15 and R Practicals 1–4.

### Research question (revised after Dr. Tariq's feedback of 18 November 2026)
Did the relationship between economic conditions and presidential approval weaken across our three proposed eras? Following the feedback, we

* use **one** economic indicator, the University of Michigan Index of Consumer Sentiment;
* show how approval responds to it in **one dynamic model**, an ADL(1,1) that is algebraically an error-correction model (Lecture 15);
* estimate the **same specification in every era** and **test directly** whether the response differs (a Chow-type joint test of era interactions, Lecture 13 and R Practical 2);
* keep the analysis interpretable whether approval and sentiment are stationary or cointegrated, and do not read a failed full-sample cointegration test as evidence of a breakdown;
* drop the instrumental-variable and competing-explanations decomposition, and avoid attributing era differences to polarisation itself.

### Variables
| Variable | Meaning and use |
|---|---|
| `A` | Gallup presidential job approval (%), monthly mean of polls ending in the month. Dependent variable. |
| `S` | Michigan Index of Consumer Sentiment (FRED `UMCSENT`, 1966 Q1 = 100). The single economic regressor. |
| `era` | 1 = 1978m1–1992m12, 2 = 1993m1–2008m12, 3 = 2009m1–2025m12. Proposal eras: polarisation terciles aligned to presidential terms. |
| `admin` | President in office at the end of the month. Lags are taken within an administration. |
| `honeymoon` | First six months of a newly inaugurated president (Reagan to Trump II). |
| `rally_gulf`, `rally_911`, `rally_iraq`, `covid` | Proposal event windows: 1991m1–m3, 2001m9–2002m3, 2003m3–m4, 2020m3–m5. |
| `P` | Elite polarisation: Republican minus Democratic mean DW-NOMINATE (dim. 1), averaged over House and Senate; constant within a Congress. Describes the eras only. |
| `interp` | 1 if approval was linearly interpolated inside an administration (11 months). |
| `polls` | Number of Gallup polls averaged in the month. |

Inference uses Newey–West HAC standard errors with Bartlett weights, $L=\lfloor 0.75\,T^{1/3}\rfloor=6$ and the $n/(n-K)$ adjustment, which matches `sandwich::NeweyWest(lag = 6, prewhite = FALSE, adjust = TRUE)` from R Practical 3. Tests use the large-sample normal and $\chi^2$ references (`coeftest(..., df = Inf)`).

## 1. Setup and data


```python
import json, warnings
from pathlib import Path
import numpy as np
import pandas as pd
import statsmodels.api as sm
import statsmodels.formula.api as smf
from scipy import stats
from statsmodels.tsa.stattools import adfuller, kpss, acf
from statsmodels.tsa.adfvalues import mackinnoncrit
from statsmodels.stats.diagnostic import acorr_breusch_godfrey, het_breuschpagan
from statsmodels.stats.stattools import jarque_bera
from statsmodels.tools.sm_exceptions import InterpolationWarning
import matplotlib.pyplot as plt

warnings.filterwarnings('ignore', category=InterpolationWarning)   # KPSS p-values are table-capped
warnings.filterwarnings('ignore', category=FutureWarning)
pd.set_option('display.width', 160)
pd.set_option('display.max_columns', 40)

ERAS = [1, 2, 3]
ERA_LABEL = {1: 'Era 1 (1978-92)', 2: 'Era 2 (1993-2008)', 3: 'Era 3 (2009-25)'}
ERA_COLOR = {1: '#305C96', 2: '#C7851A', 3: '#B03030'}   # validated: CVD-safe, >= 3:1 contrast
HAC_L = 6
RESULTS = {}            # every number quoted on the slides is stored here
OUT = Path('output')
OUT.mkdir(exist_ok=True)

FILES = ['project2_monthly_1978_2025.csv', 'presidential_approval_polls.csv']


def find_data_dir():
    # Search this folder and its parents for the Project 2 data files.
    for base in [Path.cwd(), *Path.cwd().parents]:
        for sub in ['', 'project2_data', 'data/project2', 'data']:
            folder = base / sub
            if all((folder / f).is_file() for f in FILES):
                return folder
    raise FileNotFoundError('Open this notebook inside the project that contains project2_data/.')


DATA = find_data_dir()
monthly = pd.read_csv(DATA / 'project2_monthly_1978_2025.csv')
polls = pd.read_csv(DATA / 'presidential_approval_polls.csv')
print('Data folder:', DATA)
print('Monthly file:', monthly.shape, ' Poll file:', polls.shape)
print(monthly.head(3))
```

    Data folder: /home/claude/p2/data
    Monthly file: (576, 12)  Poll file: (1433, 7)
         month  approval_pct  poll_count    presidents  missing_approval  UMCSENT  CPIAUCSL  inflation_yoy_pct  UNRATE  congress  polarization_house  \
    0  1978-01          53.5           2  jimmy-carter                 0     83.7      62.7           6.814310     6.4        95            0.573078   
    1  1978-02          48.5           2  jimmy-carter                 0     84.3      63.0           6.239460     6.3        95            0.573078   
    2  1978-03          49.5           2  jimmy-carter                 0     78.8      63.4           6.375839     6.3        95            0.573078   
    
       polarization_senate  
    0             0.588672  
    1             0.588672  
    2             0.588672  


## 2. Build the monthly approval series
The assembled UCSB file averages every poll that ends in a month. In the eight inauguration months this mixes the outgoing and incoming presidents (for example January 2009 averages Bush at 34% and Obama at 67%). We therefore assign each month to the **president in office at the end of the month** and average only that president's polls. When the new president has no poll in January (1981, 2001, 2021), the month is missing and his series starts in February.

Lags are taken **within an administration**, so the first observed month of each president is never explained by his predecessor's approval. Interior gaps (11 months, 1.9% of the sample) are linearly interpolated within the same administration and flagged; a robustness check drops them.


```python
INAUGURATION = {   # month of inauguration (20 January)
    'jimmy-carter': '1977-01', 'ronald-reagan': '1981-01', 'george-bush': '1989-01',
    'william-j-clinton': '1993-01', 'george-w-bush': '2001-01', 'barack-obama': '2009-01',
    'donald-j-trump': '2017-01', 'joseph-r-biden': '2021-01', 'donald-j-trump-2nd-term': '2025-01'}
SHORT = {'jimmy-carter': 'Carter', 'ronald-reagan': 'Reagan', 'george-bush': 'G.H.W. Bush',
         'william-j-clinton': 'Clinton', 'george-w-bush': 'G.W. Bush', 'barack-obama': 'Obama',
         'donald-j-trump': 'Trump I', 'joseph-r-biden': 'Biden', 'donald-j-trump-2nd-term': 'Trump II'}
START = pd.Series({k: pd.Period(v, 'M') for k, v in INAUGURATION.items()})
months = pd.period_range('1978-01', '2025-12', freq='M')

panel = pd.DataFrame({'month': months.astype(str)})
panel['admin'] = [START[START <= m].index[-1] for m in months]   # in office at month end

# Average only the polls about the president in office at the end of the month
polls['admin_at_month_end'] = polls['month'].map(dict(zip(panel['month'], panel['admin'])))
own = polls[polls['president'].eq(polls['admin_at_month_end'])]
by_month = own.groupby('month').agg(approval=('approval_pct', 'mean'),
                                    polls=('approval_pct', 'size')).reset_index()
panel = panel.merge(by_month, on='month', how='left')
panel['polls'] = panel['polls'].fillna(0).astype(int)

# Which months differ from the UCSB-assembled monthly mean?
check = panel.merge(monthly[['month', 'approval_pct']], on='month')
changed = check[(check['approval'] - check['approval_pct']).abs().gt(1e-4)   # file stores 6 decimals
                | check['approval'].isna().ne(check['approval_pct'].isna())]
print('Months that differ from the assembled file (transition months only):')
print(changed[['month', 'admin', 'approval_pct', 'approval']].round(2).to_string(index=False))

# Sentiment, polarisation and calendar variables
keep = ['month', 'UMCSENT', 'polarization_house', 'polarization_senate', 'congress']
panel = panel.merge(monthly[keep], on='month', how='left')
panel['S'] = panel['UMCSENT']
panel['P'] = panel[['polarization_house', 'polarization_senate']].mean(axis=1)
panel['period'] = pd.PeriodIndex(panel['month'], freq='M')
panel['t_year'] = panel['period'].dt.year + (panel['period'].dt.month - 0.5) / 12
panel['era'] = np.select([panel['month'].lt('1993-01'), panel['month'].lt('2009-01')], [1, 2], 3)
panel['admin_id'] = panel['admin'].map({k: i for i, k in enumerate(INAUGURATION)})
panel['month_in_office'] = [(p - START[a]).n + 1 for p, a in zip(panel['period'], panel['admin'])]
panel['honeymoon'] = (panel['month_in_office'].le(6) & panel['admin'].ne('jimmy-carter')).astype(int)
EVENTS = {'rally_gulf': ('1991-01', '1991-03'), 'rally_911': ('2001-09', '2002-03'),
          'rally_iraq': ('2003-03', '2003-04'), 'covid': ('2020-03', '2020-05')}
for name, (a, b) in EVENTS.items():
    panel[name] = panel['month'].between(a, b).astype(int)
CONTROLS = ['honeymoon'] + list(EVENTS)

# Interpolate interior gaps within each administration only
panel['interp'] = 0
for a, idx in panel.groupby('admin_id').groups.items():
    s = panel.loc[idx, 'approval']
    first, last = s.first_valid_index(), s.last_valid_index()
    gaps = s.loc[first:last].index[s.loc[first:last].isna()]
    panel.loc[first:last, 'approval'] = s.loc[first:last].interpolate()
    panel.loc[gaps, 'interp'] = 1
panel['A'] = panel['approval']
panel['logitA'] = np.log(panel['A'] / (100 - panel['A']))

# Lags and differences within administration
for k in range(1, 5):
    for v in ['A', 'S', 'logitA']:
        panel[f'{v}_l{k}'] = panel.groupby('admin_id')[v].shift(k)
panel['dA'] = panel['A'] - panel['A_l1']
panel['dS'] = panel['S'] - panel['S_l1']
panel['dA_l1'] = panel.groupby('admin_id')['dA'].shift(1)
panel['dS_l1'] = panel.groupby('admin_id')['dS'].shift(1)

print('\nInterpolated months:', panel.loc[panel['interp'].eq(1), 'month'].tolist())
print('Still missing (new president, no January poll):', panel.loc[panel['A'].isna(), 'month'].tolist())
print('Observed approval months:', int(panel['A'].notna().sum()), 'of', len(panel))
RESULTS['sample'] = {'calendar_months': len(panel), 'approval_months': int(panel['A'].notna().sum()),
                     'interpolated': int(panel['interp'].sum()), 'poll_rows': int(len(polls)),
                     'own_president_polls': int(len(own)),
                     'changed_months': changed[['month', 'approval_pct', 'approval']].round(2).to_dict('records'),
                     'interpolated_months': panel.loc[panel['interp'].eq(1), 'month'].tolist(),
                     'missing_months': panel.loc[panel['A'].isna(), 'month'].tolist()}
```

    Months that differ from the assembled file (transition months only):
      month                   admin  approval_pct  approval
    2001-01           george-w-bush          65.5       NaN
    2009-01            barack-obama          50.5      67.0
    2017-01          donald-j-trump          54.2      45.0
    2021-01          joseph-r-biden          34.0       NaN
    2025-01 donald-j-trump-2nd-term          43.5      47.0
    
    Interpolated months: ['1980-10', '1986-02', '1986-11', '1987-02', '1987-05', '1987-11', '1988-02', '1988-09', '1989-02', '2022-11', '2024-02']
    Still missing (new president, no January poll): ['1981-01', '2001-01', '2021-01']
    Observed approval months: 573 of 576


### Interpretation: sample construction
Only 5 inauguration months change relative to the assembled file: 2001-01 (65.5 → missing), 2009-01 (50.5 → 67.0), 2017-01 (54.2 → 45.0), 2021-01 (34.0 → missing), 2025-01 (43.5 → 47.0). In each, the assembled mean mixed the outgoing and incoming presidents; we keep only the president in office at the end of the month (1,423 of 1,433 poll rows). Three new presidents have no January poll, so **573 of 576 months** have approval. The 11 interpolated months (1980-10, 1986-02, 1986-11, 1987-02, 1987-05, 1987-11, 1988-02, 1988-09, 1989-02, 2022-11, 2024-02) all lie inside one administration; none bridges two presidents.

Because lags are taken within an administration, the first observed month of each president leaves the estimation sample, and the main model uses **564 months** (176, 189 and 199 in Eras 1–3).

## 3. Descriptive statistics by era
Means, spreads and the raw correlation between approval and sentiment. These are descriptions, not dynamic effects.


```python
def describe(d):
    a, s = d['A'].dropna(), d['S']
    both = d.dropna(subset=['A', 'S'])
    return {'months': int(len(d)), 'approval_obs': int(a.size), 'interpolated': int(d['interp'].sum()),
            'A_mean': a.mean(), 'A_sd': a.std(), 'A_min': a.min(), 'A_max': a.max(),
            'S_mean': s.mean(), 'S_sd': s.std(), 'S_min': s.min(), 'S_max': s.max(),
            'dA_sd': d['dA'].std(), 'dS_sd': d['dS'].std(),
            'corr_AS': both['A'].corr(both['S']), 'P_mean': d['P'].mean(),
            'polls_per_month': d['polls'].mean(),
            'presidents': ', '.join(dict.fromkeys(SHORT[x] for x in d['admin']))}

desc = {f'era{e}': describe(panel[panel['era'].eq(e)]) for e in ERAS}
desc['full'] = describe(panel)
RESULTS['describe'] = desc
print(pd.DataFrame(desc).T.drop(columns='presidents').round(2).T.to_string())
for k, v in desc.items():
    print(k, ':', v['presidents'])
```

                          era1       era2       era3       full
    months                 180        192        204        576
    approval_obs           179        191        203        573
    interpolated             9          0          2         11
    A_mean           52.468343  52.333595  44.689163  49.667452
    A_sd             11.883605  12.528173   5.810932  11.028612
    A_min                 28.5       27.0       36.0       27.0
    A_max                 85.6       88.0       67.0       88.0
    S_mean           82.324444  91.811458  78.519608  84.139236
    S_sd             12.306757  11.256415  13.736572  13.702005
    S_min                 51.7       55.3       50.0       50.0
    S_max                101.0      112.0      101.4      112.0
    dA_sd             4.324654   3.354918   2.214637   3.361796
    dS_sd             4.004261   3.931536    4.21993    4.05104
    corr_AS           0.429062    0.54433  -0.011172   0.396538
    P_mean            0.618833   0.720516     0.8433   0.732226
    polls_per_month   1.744444   2.578125   3.009804   2.470486
    era1 : Carter, Reagan, G.H.W. Bush
    era2 : Clinton, G.W. Bush
    era3 : Obama, Trump I, Biden, Trump II
    full : Carter, Reagan, G.H.W. Bush, Clinton, G.W. Bush, Obama, Trump I, Biden, Trump II


### Interpretation: descriptive statistics
| | Era 1 (1978–92) | Era 2 (1993–2008) | Era 3 (2009–25) |
|---|---:|---:|---:|
| Approval mean (SD), % | 52.5 (11.9) | 52.3 (12.5) | 44.7 (5.8) |
| Sentiment mean (SD) | 82.3 (12.3) | 91.8 (11.3) | 78.5 (13.7) |
| SD of monthly change: approval / sentiment | 4.3 / 4.0 | 3.4 / 3.9 | 2.2 / 4.2 |
| corr(approval, sentiment) | 0.43 | 0.54 | -0.01 |
| Polarisation P | 0.62 | 0.72 | 0.84 |

Sentiment moves as much in Era 3 as before, but approval's spread **halves** (SD 12.5 → 5.8 points) and its raw correlation with sentiment falls from 0.54 to **-0.01**. Approval in Era 3 stays between 36% and 67%, while sentiment ranges from 50.0 to 101.4. These are raw associations: they ignore dynamics, rally events and differences between presidents, which the model below handles.


```python
fig, axes = plt.subplots(3, 1, figsize=(10, 7.2), sharex=True, gridspec_kw={'height_ratios': [3, 3, 1.4]})
spans = {1: (1978, 1993), 2: (1993, 2009), 3: (2009, 2026)}
for ax, col, lab in zip(axes[:2], ['A', 'S'], ['Approval (%)', 'Consumer sentiment (index)']):
    for e, (x0, x1) in spans.items():
        ax.axvspan(x0, x1, color=ERA_COLOR[e], alpha=0.07, lw=0)
    ax.plot(panel['t_year'], panel[col], color='#101070', lw=1.1)
    ax.set_ylabel(lab)
    ax.grid(axis='y', color='0.9', lw=0.6)
    for side in ['top', 'right']:
        ax.spines[side].set_visible(False)
for e, (x0, x1) in spans.items():
    axes[0].text((x0 + x1) / 2, 93, ERA_LABEL[e], ha='center', color=ERA_COLOR[e], fontsize=9)
axes[2].step(panel['t_year'], panel['P'], where='post', color='#6E6E78', lw=1.2)
axes[2].set_ylabel('Polarisation')
axes[2].set_xlabel('Year')
for side in ['top', 'right']:
    axes[2].spines[side].set_visible(False)
axes[0].set_ylim(15, 98)
fig.suptitle('Approval, sentiment and elite polarisation, 1978-2025', x=0.01, ha='left')
fig.tight_layout()
fig.savefig(OUT / 'fig_series.png', dpi=160)
plt.show()
```

## 4. Pre-estimation: order of integration
ADF regressions include a constant (R `ur.df(type = "drift")`); the lag is chosen by BIC up to 12, with a fixed 12-lag version as a sensitivity check (R Practical 2). Reject the unit root when $\tau$ is below the 5% critical value. KPSS has stationarity as its null; reject when $\eta$ exceeds 0.463. Approval is also tested after removing each administration's mean, because KPSS over-rejects when a stationary series has level shifts.


```python
def adf(x, lags='BIC'):
    x = pd.Series(x).dropna()
    if lags == 'BIC':
        stat, p, used, nobs, cv, _ = adfuller(x, maxlag=12, regression='c', autolag='BIC')
    else:
        stat, p, used, nobs, cv = adfuller(x, maxlag=lags, regression='c', autolag=None)
    return {'tau': stat, 'p': p, 'lags': int(used), 'nobs': int(nobs), 'cv5': cv['5%']}


def kpss_test(x):
    stat, p, lags, cv = kpss(pd.Series(x).dropna(), regression='c', nlags='auto')
    return {'eta': stat, 'p': p, 'cv5': cv['5%']}


panel['A_dm'] = panel['A'] - panel.groupby('admin_id')['A'].transform('mean')
series = {'A': 'Approval A', 'S': 'Sentiment S', 'dA': 'Delta A', 'dS': 'Delta S', 'A_dm': 'A minus admin. mean'}
ur = {}
for col, name in series.items():
    row = {'ADF_tau': adf(panel[col])['tau'], 'ADF_p': adf(panel[col])['p'], 'ADF_lags': adf(panel[col])['lags'],
           'ADF12_tau': adf(panel[col], 12)['tau'], 'ADF12_p': adf(panel[col], 12)['p'],
           'KPSS_eta': kpss_test(panel[col])['eta'], 'KPSS_p': kpss_test(panel[col])['p']}
    for e in ERAS:
        sub = panel.loc[panel['era'].eq(e), col]
        row[f'ADF_tau_e{e}'] = adf(sub)['tau']
        row[f'ADF_p_e{e}'] = adf(sub)['p']
        row[f'KPSS_eta_e{e}'] = kpss_test(sub)['eta']
    ur[col] = row
ur_table = pd.DataFrame(ur).T.rename(index=series)
RESULTS['unit_root'] = ur
RESULTS['unit_root_cv'] = {'adf5_full': adf(panel['A'])['cv5'], 'kpss5': 0.463,
                           'adf5_era': adf(panel.loc[panel['era'].eq(3), 'A'])['cv5']}
print('5%% critical values: ADF full sample %.3f, ADF within era %.3f, KPSS 0.463'
      % (RESULTS['unit_root_cv']['adf5_full'], RESULTS['unit_root_cv']['adf5_era']))
print(ur_table.round(3).to_string())
```

    5% critical values: ADF full sample -2.867, ADF within era -2.876, KPSS 0.463
                         ADF_tau  ADF_p  ADF_lags  ADF12_tau  ADF12_p  KPSS_eta  KPSS_p  ADF_tau_e1  ADF_p_e1  KPSS_eta_e1  ADF_tau_e2  ADF_p_e2  KPSS_eta_e2  ADF_tau_e3  ADF_p_e3  KPSS_eta_e3
    Approval A            -4.224  0.001       0.0     -2.822    0.055     0.797   0.010      -3.071     0.029        0.727      -1.453     0.556        0.651      -4.454     0.000        0.899
    Sentiment S           -3.207  0.020       0.0     -2.390    0.145     0.388   0.082      -2.153     0.224        0.628      -1.619     0.473        0.690      -1.977     0.297        0.512
    Delta A              -22.669  0.000       0.0     -6.708    0.000     0.080   0.100     -11.282     0.000        0.067     -13.494     0.000        0.111     -17.337     0.000        0.149
    Delta S              -19.252  0.000       1.0     -7.406    0.000     0.071   0.100     -12.135     0.000        0.065     -14.954     0.000        0.265     -11.983     0.000        0.294
    A minus admin. mean   -5.188  0.000       0.0     -3.698    0.004     0.081   0.100      -3.211     0.019        0.092      -1.573     0.497        0.453      -5.014     0.000        0.130


### Interpretation: order of integration
* **Full sample.** ADF rejects a unit root for approval (τ = -4.22, p < 0.001) and for sentiment (τ = -3.21, p = 0.020) against the 5% critical value -2.87. With 12 fixed lags the evidence is weaker (p = 0.055 and 0.145): both series are **highly persistent**.
* **KPSS** does not reject stationarity of sentiment (η = 0.39 < 0.463) but rejects for approval (η = 0.80). After removing each administration's mean, approval is clearly stationary (ADF τ = -5.19; KPSS η = 0.08), so the KPSS rejection reflects level shifts between presidents, not a unit root. Approval is also bounded between 0 and 100.
* **Differences** are stationary by every test. **Within eras** (about 180–200 months) the tests have little power: sentiment never rejects a unit root inside an era, even though it does over the full sample.

**Conclusion.** We treat approval and sentiment as stationary but persistent, the case Dr. Tariq anticipated. The ADL in levels is then balanced and standard (HAC) inference applies. Because the ADL is algebraically an ECM, it also remains valid if the series are cointegrated I(1). The remaining reading, I(1) without cointegration, is checked with a first-difference model in Section 11.

## 5. Pre-estimation: Engle–Granger cointegration, full sample and by era
Lecture 15 / R Practical 4 procedure: OLS of $A_t$ on a constant and $S_t$, then an ADF regression on the residual gap with no constant and one augmentation lag (`ur.df(e, type = "none", lags = 1)`). Critical values are MacKinnon (2010) for two variables with a constant, computed for each test sample (they reproduce the $-3.419$ used in the practical).

As Dr. Tariq notes, a failure to reject in one sample does **not** show that an earlier relationship broke down. We report the test as context, not as the test of our question.


```python
def engle_granger(d, aug=1):
    d = d.dropna(subset=['A', 'S'])
    longrun = sm.OLS(d['A'], sm.add_constant(d['S'])).fit()
    e = longrun.resid.reset_index(drop=True)
    de = e.diff()
    X = pd.concat([e.shift(1).rename('e_l1')] + [de.shift(j).rename(f'de_l{j}') for j in range(1, aug + 1)], axis=1)
    reg = pd.concat([de.rename('de'), X], axis=1).dropna()
    test = sm.OLS(reg['de'], reg.drop(columns='de')).fit()
    cv = mackinnoncrit(N=2, regression='c', nobs=int(test.nobs))
    return {'beta_S': longrun.params['S'], 'delta': test.params['e_l1'], 'tau': test.tvalues['e_l1'],
            'T': int(test.nobs), 'cv1': cv[0], 'cv5': cv[1], 'cv10': cv[2],
            'reject5': bool(test.tvalues['e_l1'] < cv[1])}


print('Check against R Practical 4 (T = 74):', np.round(mackinnoncrit(N=2, regression='c', nobs=74), 3))
eg = {'full': engle_granger(panel)}
for e in ERAS:
    eg[f'era{e}'] = engle_granger(panel[panel['era'].eq(e)])
RESULTS['engle_granger'] = eg
print(pd.DataFrame(eg).T.round(3).to_string())
```

    Check against R Practical 4 (T = 74): [-4.051 -3.42  -3.102]
            beta_S     delta       tau    T       cv1       cv5      cv10 reject5
    full   0.31878 -0.079036 -4.809085  571 -3.915723 -3.346852 -3.051886    True
    era1  0.414068 -0.104642 -3.232814  177 -3.959385 -3.370868 -3.068498   False
    era2  0.604346 -0.068834 -2.562153  189 -3.955325  -3.36865 -3.066966   False
    era3 -0.004714 -0.129337 -3.924391  201 -3.951757 -3.366697 -3.065618    True


### Interpretation: Engle–Granger tests
| Sample | Static slope on S | τ | 5% critical value | Reject no cointegration? |
|---|---:|---:|---:|---|
| Full sample | 0.319 | -4.81 | -3.35 | yes |
| Era 1 | 0.414 | -3.23 | -3.37 | no |
| Era 2 | 0.604 | -2.56 | -3.37 | no |
| Era 3 | -0.005 | -3.92 | -3.37 | yes |

The pattern of rejections does **not** track the strength of the relationship. Era 2 has the largest static slope (0.60) yet does not reject; Era 3 rejects although its slope is -0.005, because approval in Era 3 is itself stationary around a flat level. A residual-based test asks whether a gap is stationary, not how strongly approval responds to sentiment. This is why, following Dr. Tariq, we do not infer a breakdown from these tests and answer the question with one dynamic specification estimated in every era.

## 6. Lag selection for the dynamic model
One pooled ADL($p,q$) with the event controls, every candidate fitted on the same sample (Lecture 13: compare information criteria only on identical observations).


```python
common = panel.dropna(subset=['A', 'S'] + [f'A_l{k}' for k in range(1, 5)] + [f'S_l{k}' for k in range(1, 5)])
grid = []
for p in range(1, 5):
    for q in range(0, 5):
        rhs = [f'A_l{k}' for k in range(1, p + 1)] + ['S'] + [f'S_l{k}' for k in range(1, q + 1)] + CONTROLS
        r = smf.ols('A ~ ' + ' + '.join(rhs), common).fit()
        grid.append({'p': p, 'q': q, 'AIC': r.aic, 'BIC': r.bic})
grid = pd.DataFrame(grid)
best_bic = grid.loc[grid['BIC'].idxmin()]
best_aic = grid.loc[grid['AIC'].idxmin()]
RESULTS['lag_selection'] = {'n': int(len(common)), 'bic_best': [int(best_bic.p), int(best_bic.q)],
                            'aic_best': [int(best_aic.p), int(best_aic.q)],
                            'table': grid.sort_values('BIC').head(6).round(2).to_dict('records')}
print('Common sample:', len(common))
print(grid.sort_values('BIC').head(8).round(2).to_string(index=False))
print('BIC choice: ADL(%d,%d)   AIC choice: ADL(%d,%d)' % (best_bic.p, best_bic.q, best_aic.p, best_aic.q))
```

    Common sample: 537
     p  q     AIC     BIC
     1  0 2748.42 2782.70
     1  1 2747.63 2786.21
     2  0 2750.13 2788.70
     2  1 2749.15 2792.01
     1  2 2749.56 2792.42
     3  0 2751.09 2793.95
     3  1 2750.30 2797.45
     2  2 2751.12 2798.26
    BIC choice: ADL(1,0)   AIC choice: ADL(1,1)


### Interpretation: lag selection
BIC selects ADL(1,0) and AIC selects ADL(1,1) on the common sample of 537 months. We use **ADL(1,1) in every era** because it nests the BIC model, maps one-to-one into the Lecture 15 error-correction form, and separates the impact effect from the long-run effect. The extra coefficient matters: in Era 3, θ₁ = -0.078 (p = 0.017), so ADL(1,0) would force Era 3's impact to persist when the data say it fades. ADL(1,0) is kept as a robustness check.

## 7. Main model: the same ADL(1,1) in every era
$$A_t=\sum_{e=1}^{3}E_{e,t}\big(c_e+\phi_e A_{t-1}+\theta_{0e}S_t+\theta_{1e}S_{t-1}\big)+\delta' D_t+\varepsilon_t$$
Every dynamic coefficient is era-specific; the event controls $D_t$ are common. Rewriting as in Lecture 15's supplementary box gives the error-correction form
$$\Delta A_t = c_e + (\phi_e-1)\Big[A_{t-1}-\tfrac{\theta_{0e}+\theta_{1e}}{1-\phi_e}S_{t-1}\Big] + \theta_{0e}\Delta S_t+\delta'D_t+\varepsilon_t,$$
so $\theta_{0e}$ is the **impact** effect, $\mathrm{LRM}_e=(\theta_{0e}+\theta_{1e})/(1-\phi_e)$ the **long-run multiplier**, and $\lambda_e=\phi_e-1$ the share of a gap closed each month (half-life $\ln 0.5/\ln\phi_e$). The same algebra is valid whether the series are stationary or cointegrated.


```python
def build(d, y='A', ylag='A', p=1, slags=(0, 1), era_col='era'):
    # Era-interacted design. Returns the estimation frame and the interacted column names.
    s_cols = ['S' if j == 0 else f'S_l{j}' for j in slags]
    dyn = [f'{ylag}_l{k}' for k in range(1, p + 1)] + s_cols
    d = d.dropna(subset=[y] + dyn).copy()
    terms = []
    for e in ERAS:
        d[f'E{e}'] = d[era_col].eq(e).astype(int)
        for c in dyn:
            d[f'E{e}_{c}'] = d[f'E{e}'] * d[c]
            terms.append(f'E{e}_{c}')
    return d, terms, s_cols, dyn


def fit_era_adl(d, y='A', ylag='A', p=1, slags=(0, 1), controls=CONTROLS, era_col='era', fe=False, L=HAC_L):
    d, terms, s_cols, dyn = build(d, y, ylag, p, slags, era_col)
    intercepts = 'C(admin_id)' if fe else 'E1 + E2 + E3'
    f = f'{y} ~ 0 + {intercepts} + ' + ' + '.join(terms + list(controls))
    ols = smf.ols(f, d).fit()
    hac = smf.ols(f, d).fit(cov_type='HAC', cov_kwds={'maxlags': L, 'use_correction': True})
    return {'ols': ols, 'hac': hac, 'data': d, 'p': p, 's_cols': s_cols, 'ylag': ylag, 'formula': f}


def long_run(m, e):
    # LRM_e = sum(theta) / (1 - sum(phi)) with an analytic delta-method gradient.
    b, V = m['hac'].params, m['hac'].cov_params()
    th = [f'E{e}_{c}' for c in m['s_cols']]
    ph = [f"E{e}_{m['ylag']}_l{k}" for k in range(1, m['p'] + 1)]
    num, den = b[th].sum(), 1 - b[ph].sum()
    g = pd.Series(0.0, index=b.index)
    g[th] = 1 / den
    g[ph] = num / den ** 2
    return num / den, float(np.sqrt(g @ V @ g)), g


main = fit_era_adl(panel)
hac, ols = main['hac'], main['ols']
print('Observations:', int(hac.nobs), ' HAC lag:', HAC_L)
print(hac.summary().tables[1])
```

    Observations: 564  HAC lag: 6
    ==============================================================================
                     coef    std err          z      P>|z|      [0.025      0.975]
    ------------------------------------------------------------------------------
    E1            -2.0134      2.455     -0.820      0.412      -6.825       2.798
    E2            -2.1099      1.435     -1.470      0.142      -4.923       0.703
    E3             3.3713      1.536      2.194      0.028       0.360       6.383
    E1_A_l1        0.8745      0.023     38.446      0.000       0.830       0.919
    E1_S           0.1228      0.094      1.309      0.191      -0.061       0.307
    E1_S_l1       -0.0219      0.100     -0.219      0.826      -0.218       0.174
    E2_A_l1        0.8692      0.042     20.850      0.000       0.788       0.951
    E2_S           0.1336      0.074      1.803      0.071      -0.012       0.279
    E2_S_l1       -0.0416      0.085     -0.487      0.626      -0.209       0.126
    E3_A_l1        0.8838      0.034     25.740      0.000       0.816       0.951
    E3_S           0.0975      0.032      3.091      0.002       0.036       0.159
    E3_S_l1       -0.0783      0.033     -2.383      0.017      -0.143      -0.014
    honeymoon      0.7226      0.818      0.884      0.377      -0.880       2.325
    rally_gulf    11.5687      1.548      7.472      0.000       8.534      14.603
    rally_911      7.7236      3.976      1.942      0.052      -0.070      15.517
    rally_iraq     7.9894      0.948      8.429      0.000       6.132       9.847
    covid          1.6651      0.558      2.982      0.003       0.571       2.759
    ==============================================================================


### Interpretation: era-specific ADL(1,1), HAC standard errors (L = 6)
| Coefficient (HAC SE) | Era 1 | Era 2 | Era 3 |
|---|---:|---:|---:|
| φ: lagged approval | 0.874 (0.023) | 0.869 (0.042) | 0.884 (0.034) |
| θ₀: sentiment, month t | 0.123 (0.094) | 0.134 (0.074) | 0.097 (0.032) |
| θ₁: sentiment, month t−1 | -0.022 (0.100) | -0.042 (0.085) | -0.078 (0.033) |
| Intercept | -2.01 (2.45) | -2.11 (1.44) | 3.37 (1.54) |

* **Persistence** is the same in every era: φ ranges from 0.869 to 0.884, so 12–13% of any gap to equilibrium closes each month (half-life 4.9–5.6 months), and each 95% interval lies below one.
* **Impact.** A one-point rise in sentiment raises approval by 0.123, 0.134 and 0.097 points in the same month. The Era 3 estimate is the most precise (p = 0.002).
* **The difference is θ₁.** In Eras 1–2, θ₁ is small and insignificant, so the impact accumulates through persistence. In Era 3, θ₁ = -0.078 (p = 0.017) cancels most of the impact the next month: approval reacts to **news** in sentiment but does not settle at a new level.
* **Event controls** (common to all eras): Gulf War 11.6 points per month (p < 0.001), Iraq invasion 8.0 (p < 0.001), 9/11 7.7 (p = 0.052), COVID onset 1.7 (p = 0.003), honeymoon 0.7 (p = 0.377). In an ADL each effect then decays at rate φ.

R² = 0.924, regression standard error 3.10 points, n = 564. Coefficients are conditional associations under contemporaneous exogeneity of sentiment, not causal effects.


```python
# Check: statsmodels HAC = R sandwich::NeweyWest(lag = 6, prewhite = FALSE, adjust = TRUE)
X, u = ols.model.exog, ols.resid.to_numpy()
n, K = X.shape
G = X * u[:, None]
S = G.T @ G
for j in range(1, HAC_L + 1):
    Sj = G[j:].T @ G[:-j]
    S += (1 - j / (HAC_L + 1)) * (Sj + Sj.T)
XtXi = np.linalg.inv(X.T @ X)
V_manual = n / (n - K) * XtXi @ S @ XtXi
print('Max |difference| between manual Bartlett NW and statsmodels HAC:',
      float(np.max(np.abs(V_manual - hac.cov_params().to_numpy()))))
```

    Max |difference| between manual Bartlett NW and statsmodels HAC: 1.4199752484955752e-12


### Interpretation: HAC check
The hand-coded Bartlett Newey–West matrix (L = 6, n/(n−K) adjustment, no prewhitening) equals statsmodels' HAC matrix to machine precision, so our standard errors are those R Practical 3 would give with `NeweyWest(..., lag = 6, prewhite = FALSE, adjust = TRUE)`.

## 8. Impact, long-run response and the direct tests of equality across eras


```python
b, V = hac.params, hac.cov_params()
rows, grads = {}, {}
for e in ERAS:
    lrm, se, g = long_run(main, e)
    grads[e] = g
    phi = b[f'E{e}_A_l1']
    rows[e] = {'theta0': b[f'E{e}_S'], 'se_theta0': hac.bse[f'E{e}_S'], 'p_theta0': hac.pvalues[f'E{e}_S'],
               'theta1': b[f'E{e}_S_l1'], 'se_theta1': hac.bse[f'E{e}_S_l1'], 'p_theta1': hac.pvalues[f'E{e}_S_l1'],
               'phi': phi, 'se_phi': hac.bse[f'E{e}_A_l1'], 'phi_ci_hi': phi + 1.96 * hac.bse[f'E{e}_A_l1'],
               'c': b[f'E{e}'], 'se_c': hac.bse[f'E{e}'],
               'gamma': b[f'E{e}_S'] + b[f'E{e}_S_l1'], 'lambda': phi - 1,
               'lrm': lrm, 'se_lrm': se, 'z_lrm': lrm / se, 'p_lrm': 2 * stats.norm.sf(abs(lrm / se)),
               'lrm_lo': lrm - 1.96 * se, 'lrm_hi': lrm + 1.96 * se,
               'half_life': np.log(0.5) / np.log(phi), 'impact10': 10 * b[f'E{e}_S'], 'lrm10': 10 * lrm}
coef = pd.DataFrame(rows)
print(coef.round(3).to_string())


def wald(restrictions):
    w = hac.wald_test(restrictions, scalar=True)
    return {'chi2': float(w.statistic), 'df': int(w.df_denom), 'p': float(w.pvalue)}


tests = {
    'impact_equal': wald('E1_S = E2_S, E2_S = E3_S'),
    'theta_equal': wald('E1_S = E2_S, E2_S = E3_S, E1_S_l1 = E2_S_l1, E2_S_l1 = E3_S_l1'),
    'gamma_equal': wald('E1_S + E1_S_l1 = E2_S + E2_S_l1, E2_S + E2_S_l1 = E3_S + E3_S_l1'),
    'phi_equal': wald('E1_A_l1 = E2_A_l1, E2_A_l1 = E3_A_l1'),
    'chow_all': wald('E1 = E2, E2 = E3, E1_A_l1 = E2_A_l1, E2_A_l1 = E3_A_l1, E1_S = E2_S, '
                     'E2_S = E3_S, E1_S_l1 = E2_S_l1, E2_S_l1 = E3_S_l1')}
# Long-run multipliers are nonlinear: delta-method Wald test of LRM1 = LRM2 = LRM3
L = np.array([rows[1]['lrm'] - rows[2]['lrm'], rows[2]['lrm'] - rows[3]['lrm']])
Gm = np.vstack([grads[1] - grads[2], grads[2] - grads[3]])
W = float(L @ np.linalg.inv(Gm @ V.to_numpy() @ Gm.T) @ L)
tests['lrm_equal'] = {'chi2': W, 'df': 2, 'p': float(stats.chi2.sf(W, 2))}
for a, c in [(1, 2), (1, 3), (2, 3)]:
    d_ = rows[c]['lrm'] - rows[a]['lrm']
    s_ = float(np.sqrt((grads[c] - grads[a]) @ V @ (grads[c] - grads[a])))
    tests[f'lrm{c}_minus_lrm{a}'] = {'diff': d_, 'se': s_, 'z': d_ / s_, 'p': 2 * stats.norm.sf(abs(d_ / s_)),
                                    'p_one_sided': stats.norm.cdf(d_ / s_), 'lo': d_ - 1.96 * s_, 'hi': d_ + 1.96 * s_}
# Classical Chow F (homoskedastic errors), for reference only
chow_f = ols.f_test('E1 = E2, E2 = E3, E1_A_l1 = E2_A_l1, E2_A_l1 = E3_A_l1, E1_S = E2_S, '
                    'E2_S = E3_S, E1_S_l1 = E2_S_l1, E2_S_l1 = E3_S_l1')
tests['chow_classical_F'] = {'F': float(chow_f.fvalue), 'df1': int(chow_f.df_num), 'df2': int(chow_f.df_denom),
                             'p': float(chow_f.pvalue)}
RESULTS['main'] = {'n': int(hac.nobs), 'eras': {str(e): rows[e] for e in ERAS}, 'tests': tests,
                   'controls': {c: {'b': hac.params[c], 'se': hac.bse[c], 'p': hac.pvalues[c]} for c in CONTROLS},
                   'r2': ols.rsquared, 'sigma': float(np.sqrt(ols.scale)),
                   'n_by_era': {str(e): int(main['data']['era'].eq(e).sum()) for e in ERAS}}
print(pd.DataFrame(tests).T.round(4).to_string())
```

                   1      2      3
    theta0     0.123  0.134  0.097
    se_theta0  0.094  0.074  0.032
    p_theta0   0.191  0.071  0.002
    theta1    -0.022 -0.042 -0.078
    se_theta1  0.100  0.085  0.033
    p_theta1   0.826  0.626  0.017
    phi        0.874  0.869  0.884
    se_phi     0.023  0.042  0.034
    phi_ci_hi  0.919  0.951  0.951
    c         -2.013 -2.110  3.371
    se_c       2.455  1.435  1.536
    gamma      0.101  0.092  0.019
    lambda    -0.126 -0.131 -0.116
    lrm        0.803  0.704  0.165
    se_lrm     0.237  0.109  0.094
    z_lrm      3.385  6.481  1.753
    p_lrm      0.001  0.000  0.080
    lrm_lo     0.338  0.491 -0.019
    lrm_hi     1.269  0.917  0.349
    half_life  5.168  4.946  5.610
    impact10   1.228  1.336  0.975
    lrm10      8.035  7.037  1.649
                         chi2   df       p    diff      se       z  p_one_sided      lo      hi       F  df1    df2
    impact_equal       0.2375  2.0  0.8880     NaN     NaN     NaN          NaN     NaN     NaN     NaN  NaN    NaN
    theta_equal       12.0051  4.0  0.0173     NaN     NaN     NaN          NaN     NaN     NaN     NaN  NaN    NaN
    gamma_equal       11.4351  2.0  0.0033     NaN     NaN     NaN          NaN     NaN     NaN     NaN  NaN    NaN
    phi_equal          0.0849  2.0  0.9584     NaN     NaN     NaN          NaN     NaN     NaN     NaN  NaN    NaN
    chow_all          18.8145  8.0  0.0159     NaN     NaN     NaN          NaN     NaN     NaN     NaN  NaN    NaN
    lrm_equal         16.6109  2.0  0.0002     NaN     NaN     NaN          NaN     NaN     NaN     NaN  NaN    NaN
    lrm2_minus_lrm1       NaN  NaN  0.7026 -0.0998  0.2614 -0.3818       0.3513 -0.6121  0.4125     NaN  NaN    NaN
    lrm3_minus_lrm1       NaN  NaN  0.0124 -0.6386  0.2553 -2.5011       0.0062 -1.1391 -0.1382     NaN  NaN    NaN
    lrm3_minus_lrm2       NaN  NaN  0.0002 -0.5388  0.1446 -3.7257       0.0001 -0.8223 -0.2554     NaN  NaN    NaN
    chow_classical_F      NaN  NaN  0.0376     NaN     NaN     NaN          NaN     NaN     NaN  2.0631  8.0  547.0


### Interpretation: impact, long run and the direct tests
| | Era 1 | Era 2 | Era 3 |
|---|---:|---:|---:|
| Impact of +10 sentiment, pp | 1.23 | 1.34 | 0.97 |
| Long-run multiplier, pp per point (SE) | **0.803** (0.237) | **0.704** (0.109) | **0.165** (0.094) |
| 95% CI for LRM | [0.34, 1.27] | [0.49, 0.92] | [-0.02, 0.35] |
| Long-run effect of +10 sentiment, pp | 8.0 | 7.0 | 1.6 |
| Adjustment λ = φ − 1 | -0.126 | -0.131 | -0.116 |

| Hypothesis (HAC Wald) | χ² (df) | p-value |
|---|---:|---:|
| Equal impact θ₀ across eras | 0.24 (2) | 0.888 |
| Equal long-run multipliers (delta method) | **16.61** (2) | **< 0.001** |
| Equal θ₀ and θ₁ | 12.01 (4) | 0.017 |
| Equal persistence φ | 0.08 (2) | 0.958 |
| Chow: all era coefficients equal | 18.81 (8) | 0.016 |

**Reading.** On impact, approval responds to sentiment about equally in all three eras (p = 0.888). In the long run it does not: a sustained 10-point rise in sentiment is associated with about 8 points of approval in Era 1 and 7 in Era 2, but only 1.6 in Era 3, an estimate not significant at 5% (p = 0.080). The Era 3 long-run multiplier is 0.64 lower than Era 1's (95% CI [-1.14, -0.14], p = 0.012) and 0.54 lower than Era 2's (p < 0.001), while Eras 1 and 2 do not differ (p = 0.703). Persistence is unchanged (p = 0.958), so the weakening comes entirely from the sentiment terms. The classical homoskedastic Chow F gives the same verdict (F(8,547) = 2.06, p = 0.038), but because error variances differ by era (Section 10) the HAC Wald version is the one we rely on.

## 9. How approval responds: dynamic multipliers by era
Cumulative response of approval to a **permanent 10-point rise** in sentiment from month 0 (about 0.8 of a within-era standard deviation): $m_0=10\theta_0$, $m_h=\phi m_{h-1}+10(\theta_0+\theta_1)$, which converges to $10\cdot\mathrm{LRM}$. 95% bands use the delta method with the HAC covariance.


```python
H = 36


def multiplier_path(beta, e, size=10.0, horizon=H):
    th0, th1, phi = beta[f'E{e}_S'], beta[f'E{e}_S_l1'], beta[f'E{e}_A_l1']
    path = [size * th0]
    for _ in range(horizon):
        path.append(phi * path[-1] + size * (th0 + th1))
    return np.array(path)


def path_se(e, eps=1e-6):
    base = multiplier_path(b, e)
    J = np.zeros((H + 1, len(b)))
    for k, name in enumerate(b.index):
        if not name.startswith(f'E{e}_'):
            continue
        up, dn = b.copy(), b.copy()
        up[name] += eps
        dn[name] -= eps
        J[:, k] = (multiplier_path(up, e) - multiplier_path(dn, e)) / (2 * eps)
    return base, np.sqrt(np.einsum('ij,jk,ik->i', J, V.to_numpy(), J))


dm = {}
for e in ERAS:
    m, s = path_se(e)
    dm[e] = pd.DataFrame({'h': range(H + 1), 'm': m, 'lo': m - 1.96 * s, 'hi': m + 1.96 * s})
table = pd.DataFrame({ERA_LABEL[e]: dm[e].set_index('h')['m'] for e in ERAS}).loc[[0, 1, 3, 6, 12, 24, 36]]
print('Approval response (pp) to a sustained +10 sentiment shock:')
print(table.round(2).to_string())
RESULTS['multipliers'] = {str(e): dm[e].round(4).to_dict('list') for e in ERAS}

fig, ax = plt.subplots(figsize=(8, 4.2))
for e in ERAS:
    ax.fill_between(dm[e]['h'], dm[e]['lo'], dm[e]['hi'], color=ERA_COLOR[e], alpha=0.12, lw=0)
    ax.plot(dm[e]['h'], dm[e]['m'], color=ERA_COLOR[e], lw=2, label=ERA_LABEL[e])
    ax.text(H + 0.6, dm[e]['m'].iloc[-1], f"{dm[e]['m'].iloc[-1]:.1f}", color=ERA_COLOR[e], va='center', fontsize=9)
ax.axhline(0, color='0.6', lw=0.8)
ax.set_xlabel('Months after a sustained 10-point rise in sentiment')
ax.set_ylabel('Change in approval (pp)')
ax.legend(frameon=False, loc='upper left')
for side in ['top', 'right']:
    ax.spines[side].set_visible(False)
fig.tight_layout()
fig.savefig(OUT / 'fig_multipliers.png', dpi=160)
plt.show()
```

    Approval response (pp) to a sustained +10 sentiment shock:
        Era 1 (1978-92)  Era 2 (1993-2008)  Era 3 (2009-25)
    h                                                      
    0              1.23               1.34             0.97
    1              2.08               2.08             1.05
    3              3.48               3.29             1.18
    6              4.99               4.58             1.33
    12             6.67               5.98             1.50
    24             7.76               6.84             1.61
    36             7.98               7.00             1.64


### Interpretation: dynamic multipliers
| Months after a sustained +10 rise | 0 | 6 | 12 | 24 | 36 |
|---|---:|---:|---:|---:|---:|
| Era 1 | 1.23 | 4.99 | 6.67 | 7.76 | 7.98 |
| Era 2 | 1.34 | 4.58 | 5.98 | 6.84 | 7.00 |
| Era 3 | 0.97 | 1.33 | 1.50 | 1.61 | 1.64 |

In Eras 1 and 2 the response builds month after month: within a year approval is about 6.7 and 6.0 points higher and it settles near 8 and 7 points. In Era 3 the response starts at a similar 1.0 points and then barely grows, reaching 1.6 points after three years. Era 3's band includes zero at long horizons. The Era 1 and Era 2 bands are wide (Era 1 especially), but their lower 95% bounds lie above Era 3's point estimate from the second month on. The formal comparison is the long-run test in Section 8.

## 10. Post-estimation diagnostics
* **Serial correlation**: Breusch–Godfrey LM tests at orders 1, 6 and 12 with zero-filled initial lagged residuals (`bgtest(..., type = "Chisq", fill = 0)`), reproduced by hand at order 1. With a lagged dependent variable, remaining serial correlation would make OLS inconsistent (Lecture 14), so this is the key check.
* **Heteroskedasticity**: Breusch–Pagan on the era dummies and on all regressors. Unequal error variances also mean the classical Chow F-test is unreliable, so we use the HAC Wald version.
* **Normality**: Jarque–Bera. Inference is asymptotic and does not need normality; outliers are handled in the robustness section.
* **Dynamic stability**: $|\phi_e|<1$ in every era, so each LRM is finite and shocks fade.


```python
resid = ols.resid
diag = {}
for k in [1, 6, 12]:
    lm, lmp, _, _ = acorr_breusch_godfrey(ols, nlags=k)
    diag[f'BG{k}'] = {'LM': float(lm), 'p': float(lmp)}
# Reproduce BG(1) by hand, as in R Practical 3
aux = pd.DataFrame(ols.model.exog, columns=ols.model.exog_names, index=resid.index)
aux['e_l1'] = np.r_[0.0, resid.to_numpy()[:-1]]
aux_fit = sm.OLS(resid, aux).fit()
diag['BG1_manual'] = {'LM': float(aux_fit.nobs * aux_fit.rsquared)}

era_d = pd.get_dummies(main['data']['era'], prefix='era', drop_first=True).astype(float)
bp_era = het_breuschpagan(resid, sm.add_constant(era_d))
# Same column space as the model (E1 = 1 - E2 - E3), written with an explicit constant
exog_all = pd.DataFrame(ols.model.exog, columns=ols.model.exog_names, index=resid.index).drop(columns='E1')
bp_all = het_breuschpagan(resid, sm.add_constant(exog_all))
diag['BP_era'] = {'LM': float(bp_era[0]), 'p': float(bp_era[1]), 'df': int(era_d.shape[1])}
diag['BP_all'] = {'LM': float(bp_all[0]), 'p': float(bp_all[1])}
diag['resid_sd'] = {str(e): float(resid[main['data']['era'].eq(e)].std()) for e in ERAS}
jb = jarque_bera(resid)
diag['JB'] = {'JB': float(jb[0]), 'p': float(jb[1]), 'skew': float(jb[2]), 'kurtosis': float(jb[3])}
std = resid / resid.std()
diag['outliers'] = main['data'].loc[std.abs().gt(3), 'month'].tolist()
diag['phi_upper95'] = {str(e): rows[e]['phi_ci_hi'] for e in ERAS}
# Sensitivity of the long-run test to the HAC truncation lag
sens = {}
for LL in [0, 6, 12]:
    mm = fit_era_adl(panel, L=LL)
    gg = {e: long_run(mm, e) for e in ERAS}
    VV = mm['hac'].cov_params().to_numpy()
    LLv = np.array([gg[1][0] - gg[2][0], gg[2][0] - gg[3][0]])
    GG = np.vstack([gg[1][2] - gg[2][2], gg[2][2] - gg[3][2]])
    WW = float(LLv @ np.linalg.inv(GG @ VV @ GG.T) @ LLv)
    sens[str(LL)] = {'se_lrm': [gg[e][1] for e in ERAS], 'W': WW, 'p': float(stats.chi2.sf(WW, 2))}
diag['hac_sensitivity'] = sens
RESULTS['diagnostics'] = diag
print(json.dumps(diag, indent=1, default=float))

r_acf = acf(resid, nlags=24, fft=False)[1:]
fig, ax = plt.subplots(figsize=(8, 2.8))
ax.vlines(range(1, 25), 0, r_acf, color='#101070', lw=2)
band = 1.96 / np.sqrt(len(resid))
ax.axhline(band, color='#B03030', lw=0.8)
ax.axhline(-band, color='#B03030', lw=0.8)
ax.axhline(0, color='0.5', lw=0.6)
ax.set_xlabel('Lag (months)')
ax.set_ylabel('Residual ACF')
for side in ['top', 'right']:
    ax.spines[side].set_visible(False)
fig.tight_layout()
fig.savefig(OUT / 'fig_resid_acf.png', dpi=160)
plt.show()
RESULTS['resid_acf'] = [float(x) for x in r_acf]
```

    {
     "BG1": {
      "LM": 0.4604261267844545,
      "p": 0.49742488959336617
     },
     "BG6": {
      "LM": 5.223185404513249,
      "p": 0.5155231981320854
     },
     "BG12": {
      "LM": 11.758518696719545,
      "p": 0.4652631241741185
     },
     "BG1_manual": {
      "LM": 0.4604261267844545
     },
     "BP_era": {
      "LM": 19.358074691247673,
      "p": 6.258171935277806e-05,
      "df": 2
     },
     "BP_all": {
      "LM": 82.91261324248428,
      "p": 4.947515990372609e-11
     },
     "resid_sd": {
      "1": 3.880285203489631,
      "2": 3.0512502990932044,
      "3": 2.0994156728374693
     },
     "JB": {
      "JB": 469.601232567038,
      "p": 1.0650941530502114e-102,
      "skew": 0.7353644056541939,
      "kurtosis": 7.221372754999594
     },
     "outliers": [
      "1979-12",
      "1989-06",
      "1990-01",
      "1990-08",
      "1990-10",
      "2001-09",
      "2020-06"
     ],
     "phi_upper95": {
      "1": 0.9190676839119306,
      "2": 0.9509542206198743,
      "3": 0.9510634863202774
     },
     "hac_sensitivity": {
      "0": {
       "se_lrm": [
        0.23019839840610853,
        0.12566790011179726,
        0.11240737751350706
       ],
       "W": 12.918563056563217,
       "p": 0.0015659203758289187
      },
      "6": {
       "se_lrm": [
        0.2373642862881097,
        0.1085749446323864,
        0.09405549050952687
       ],
       "W": 16.61092597855007,
       "p": 0.0002471628840024111
      },
      "12": {
       "se_lrm": [
        0.19036454896073635,
        0.10693002302191654,
        0.09636769906992715
       ],
       "W": 17.124438813918445,
       "p": 0.00019119448403370502
      }
     }
    }


### Interpretation: post-estimation diagnostics
| Check | Statistic | p-value | Reading |
|---|---:|---:|---|
| Breusch–Godfrey, order 1 | LM = 0.46 | 0.497 | No first-order serial correlation; manual LM = 0.46 matches |
| Breusch–Godfrey, order 6 | LM = 5.22 | 0.516 | No dependence through 6 months |
| Breusch–Godfrey, order 12 | LM = 11.76 | 0.465 | No dependence through a year |
| Breusch–Pagan on era dummies | LM = 19.36 | < 0.001 | Residual SD 3.88 / 3.05 / 2.10 by era |
| Breusch–Pagan on all regressors | LM = 82.91 | < 0.001 | Heteroskedastic |
| Jarque–Bera | JB = 469.6 | < 0.001 | Skew 0.74, kurtosis 7.22 |

* With a lagged dependent variable, serial correlation would make OLS **inconsistent** (Lecture 14). BG does not reject at any order, so contemporaneous exogeneity of $A_{t-1}$ is not contradicted and one lag of approval captures the dynamics.
* Errors are **heteroskedastic across eras**: Era 3 residuals are about half as variable as Era 1's. This justifies Newey–West inference and the Wald form of the Chow test.
* Residuals are **non-normal** because of rally-type months (1979-12, 1989-06, 1990-01, 1990-08, 1990-10, 2001-09, 2020-06). Inference is asymptotic and does not need normality; Section 11 adds impulse dummies for these months.
* **Stability**: the upper 95% bounds for φ are 0.919, 0.951 and 0.951, all below one, so each LRM is finite.
* **HAC lag.** The LRM-equality test gives p = 0.002 with White (HC0) errors, < 0.001 with L = 6 and < 0.001 with L = 12. The conclusion does not depend on L.

## 11. Robustness: same question, different choices
Each row re-estimates the era-interacted model with one change and reports the three long-run multipliers, the Era 3 minus Era 1 difference and the joint equality test. Logit results are converted to percentage points at each era's mean approval, $\partial A/\partial a=\bar A_e(100-\bar A_e)/100$.


```python
def summarize(m, scale=None):
    out = {'n': int(m['hac'].nobs)}
    g = {e: long_run(m, e) for e in ERAS}
    Vm = m['hac'].cov_params().to_numpy()
    sc = scale or {e: 1.0 for e in ERAS}
    for e in ERAS:
        out[f'LRM{e}'] = g[e][0] * sc[e]
        out[f'se{e}'] = g[e][1] * sc[e]
    Lv = np.array([g[1][0] * sc[1] - g[2][0] * sc[2], g[2][0] * sc[2] - g[3][0] * sc[3]])
    Gv = np.vstack([g[1][2] * sc[1] - g[2][2] * sc[2], g[2][2] * sc[2] - g[3][2] * sc[3]])
    Wv = float(Lv @ np.linalg.inv(Gv @ Vm @ Gv.T) @ Lv)
    d31 = g[3][0] * sc[3] - g[1][0] * sc[1]
    s31 = float(np.sqrt((g[3][2] * sc[3] - g[1][2] * sc[1]) @ Vm @ (g[3][2] * sc[3] - g[1][2] * sc[1])))
    out.update({'W': Wv, 'p_equal': float(stats.chi2.sf(Wv, 2)), 'd31': d31, 'p31': 2 * stats.norm.sf(abs(d31 / s31)),
                'BG12_p': float(acorr_breusch_godfrey(m['ols'], nlags=12)[1])})
    return out


rob = {}
rob['Baseline ADL(1,1)'] = summarize(main)
rob['HAC lag L = 12'] = summarize(fit_era_adl(panel, L=12))
rob['Administration fixed effects'] = summarize(fit_era_adl(panel, fe=True))
rob['ADL(1,0), BIC choice'] = summarize(fit_era_adl(panel, slags=(0,)))
rob['ADL(2,2)'] = summarize(fit_era_adl(panel, p=2, slags=(0, 1, 2)))
mA = {e: panel.loc[panel['era'].eq(e), 'A'].mean() for e in ERAS}
rob['Logit approval (pp at era mean)'] = summarize(fit_era_adl(panel, y='logitA', ylag='logitA'),
                                                   scale={e: mA[e] * (100 - mA[e]) / 100 for e in ERAS})
rob['Lagged sentiment only (S_t-1, S_t-2)'] = summarize(fit_era_adl(panel, slags=(1, 2)))
no_interp = panel[panel['interp'].eq(0) & panel.groupby('admin_id')['interp'].shift(1).fillna(0).eq(0)]
rob['Drop interpolated months'] = summarize(fit_era_adl(no_interp))
panel['era_tercile'] = np.select([panel['month'].lt('1995-01'), panel['month'].lt('2011-01')], [1, 2], 3)
rob['Exact polarisation terciles (1995, 2011)'] = summarize(fit_era_adl(panel, era_col='era_tercile'))
panel['rally_iran'] = panel['month'].between('1979-11', '1980-01').astype(int)
panel['rally_kuwait'] = panel['month'].between('1990-08', '1990-09').astype(int)
rob['Add Iran-hostage and Kuwait rallies'] = summarize(fit_era_adl(panel, controls=CONTROLS + ['rally_iran', 'rally_kuwait']))
for m_ in diag['outliers']:
    panel['imp_' + m_.replace('-', '_')] = panel['month'].eq(m_).astype(int)
rob['Impulse dummies for |resid| > 3 sd'] = summarize(
    fit_era_adl(panel, controls=CONTROLS + ['imp_' + m_.replace('-', '_') for m_ in diag['outliers']]))
rob['End before Michigan web switch (2024m3)'] = summarize(fit_era_adl(panel[panel['month'].le('2024-03')]))
rob['No event controls'] = summarize(fit_era_adl(panel, controls=[]))
rob_table = pd.DataFrame(rob).T
RESULTS['robustness'] = rob
print(rob_table[['n', 'LRM1', 'se1', 'LRM2', 'se2', 'LRM3', 'se3', 'd31', 'p31', 'p_equal', 'BG12_p']].round(3).to_string())
```

                                                  n   LRM1    se1   LRM2    se2   LRM3    se3    d31    p31  p_equal  BG12_p
    Baseline ADL(1,1)                         564.0  0.803  0.237  0.704  0.109  0.165  0.094 -0.639  0.012    0.000   0.465
    HAC lag L = 12                            564.0  0.803  0.190  0.704  0.107  0.165  0.096 -0.639  0.003    0.000   0.465
    Administration fixed effects              564.0  0.683  0.227  0.538  0.152  0.142  0.080 -0.541  0.023    0.008   0.353
    ADL(1,0), BIC choice                      564.0  0.807  0.230  0.730  0.119  0.200  0.098 -0.607  0.015    0.001   0.419
    ADL(2,2)                                  555.0  0.794  0.247  0.750  0.113  0.242  0.130 -0.552  0.050    0.009   0.183
    Logit approval (pp at era mean)           564.0  0.797  0.227  0.710  0.104  0.163  0.094 -0.635  0.010    0.000   0.262
    Lagged sentiment only (S_t-1, S_t-2)      558.0  0.754  0.222  0.728  0.126  0.112  0.097 -0.641  0.008    0.000   0.320
    Drop interpolated months                  542.0  0.823  0.228  0.701  0.109  0.168  0.095 -0.655  0.008    0.000   0.764
    Exact polarisation terciles (1995, 2011)  564.0  0.744  0.251  0.574  0.113  0.169  0.086 -0.575  0.030    0.005   0.374
    Add Iran-hostage and Kuwait rallies       564.0  0.966  0.182  0.705  0.109  0.164  0.094 -0.802  0.000    0.000   0.510
    Impulse dummies for |resid| > 3 sd        564.0  0.843  0.180  0.696  0.137  0.173  0.099 -0.671  0.001    0.000   0.885
    End before Michigan web switch (2024m3)   544.0  0.801  0.236  0.706  0.109  0.100  0.092 -0.702  0.006    0.000   0.470
    No event controls                         564.0  0.848  0.379  0.388  0.534  0.185  0.097 -0.663  0.090    0.227   0.070


### Interpretation: robustness
| Specification | n | LRM Era 1 | LRM Era 2 | LRM Era 3 | Era 3 − Era 1 [p] | Equal LRMs p | BG(12) p |
|---|---:|---:|---:|---:|---:|---:|---:|
| Baseline ADL(1,1) | 564 | 0.80 (0.24) | 0.70 (0.11) | 0.16 (0.09) | -0.64 [0.012] | < 0.001 | 0.465 |
| HAC lag L = 12 | 564 | 0.80 (0.19) | 0.70 (0.11) | 0.16 (0.10) | -0.64 [0.003] | < 0.001 | 0.465 |
| Administration fixed effects | 564 | 0.68 (0.23) | 0.54 (0.15) | 0.14 (0.08) | -0.54 [0.023] | 0.008 | 0.353 |
| ADL(1,0), BIC choice | 564 | 0.81 (0.23) | 0.73 (0.12) | 0.20 (0.10) | -0.61 [0.015] | < 0.001 | 0.419 |
| ADL(2,2) | 555 | 0.79 (0.25) | 0.75 (0.11) | 0.24 (0.13) | -0.55 [0.050] | 0.009 | 0.183 |
| Logit approval (pp at era mean) | 564 | 0.80 (0.23) | 0.71 (0.10) | 0.16 (0.09) | -0.63 [0.010] | < 0.001 | 0.262 |
| Lagged sentiment only (S_t-1, S_t-2) | 558 | 0.75 (0.22) | 0.73 (0.13) | 0.11 (0.10) | -0.64 [0.008] | < 0.001 | 0.320 |
| Drop interpolated months | 542 | 0.82 (0.23) | 0.70 (0.11) | 0.17 (0.10) | -0.66 [0.008] | < 0.001 | 0.764 |
| Exact polarisation terciles (1995, 2011) | 564 | 0.74 (0.25) | 0.57 (0.11) | 0.17 (0.09) | -0.58 [0.030] | 0.005 | 0.374 |
| Add Iran-hostage and Kuwait rallies | 564 | 0.97 (0.18) | 0.70 (0.11) | 0.16 (0.09) | -0.80 [< 0.001] | < 0.001 | 0.510 |
| Impulse dummies for |resid| > 3 sd | 564 | 0.84 (0.18) | 0.70 (0.14) | 0.17 (0.10) | -0.67 [0.001] | < 0.001 | 0.885 |
| End before Michigan web switch (2024m3) | 544 | 0.80 (0.24) | 0.71 (0.11) | 0.10 (0.09) | -0.70 [0.006] | < 0.001 | 0.470 |
| No event controls | 564 | 0.85 (0.38) | 0.39 (0.53) | 0.18 (0.10) | -0.66 [0.090] | 0.227 | 0.070 |

Across every specification that keeps the event controls, the Era 3 long-run multiplier lies between 0.10 and 0.24, less than half of the smallest Era 1 or Era 2 estimate in any of them (0.54). The Era 3 − Era 1 difference is negative in every row; it is significant at 5% in every case except ADL(2,2) (p = 0.050). The pattern survives administration fixed effects (which use only variation within a presidency), the logit transform, using only lagged sentiment (which removes same-month feedback from approval to sentiment), the exact polarisation-tercile dates, extra rally events, impulse dummies for outliers, and ending the sample before the Michigan survey moved online in 2024.

The one exception is instructive: **without event controls**, the Era 2 estimate becomes imprecise (0.39, SE 0.53) because the 9/11 and Iraq rallies raised approval while sentiment was falling. Era 3's multiplier stays small (0.18) even then.

### Robustness to the I(1) reading: a first-difference model
If both series were I(1) and not cointegrated, only short-run effects would be estimable. We fit the era-interacted model in first differences (event dummies also differenced) and test whether the impact of $\Delta S_t$ differs across eras.


```python
fd = panel.copy()
for c in CONTROLS:
    fd['d_' + c] = fd[c] - fd.groupby('admin_id')[c].shift(1)
fd = fd.dropna(subset=['dA', 'dA_l1', 'dS', 'dS_l1'])
terms = []
for e in ERAS:
    fd[f'E{e}'] = fd['era'].eq(e).astype(int)
    for c in ['dA_l1', 'dS', 'dS_l1']:
        fd[f'E{e}_{c}'] = fd[f'E{e}'] * fd[c]
        terms.append(f'E{e}_{c}')
f_fd = 'dA ~ 0 + E1 + E2 + E3 + ' + ' + '.join(terms + ['d_' + c for c in CONTROLS])
fd_ols = smf.ols(f_fd, fd).fit()
fd_hac = smf.ols(f_fd, fd).fit(cov_type='HAC', cov_kwds={'maxlags': HAC_L, 'use_correction': True})
w_fd = fd_hac.wald_test('E1_dS = E2_dS, E2_dS = E3_dS', scalar=True)
RESULTS['first_difference'] = {
    'n': int(fd_hac.nobs),
    'impact': {str(e): {'b': fd_hac.params[f'E{e}_dS'], 'se': fd_hac.bse[f'E{e}_dS']} for e in ERAS},
    'impact_equal': {'chi2': float(w_fd.statistic), 'p': float(w_fd.pvalue)},
    'BG12_p': float(acorr_breusch_godfrey(fd_ols, nlags=12)[1])}
print(json.dumps(RESULTS['first_difference'], indent=1, default=float))
```

    {
     "n": 555,
     "impact": {
      "1": {
       "b": 0.15564734876445285,
       "se": 0.09215006260324014
      },
      "2": {
       "b": 0.13645934987932853,
       "se": 0.06885412802690359
      },
      "3": {
       "b": 0.1193091960615355,
       "se": 0.034126453288192346
      }
     },
     "impact_equal": {
      "chi2": 0.160098238270075,
      "p": 0.9230710048237406
     },
     "BG12_p": 0.004872301198675649
    }


### Interpretation: first-difference model
The impact of ΔS on ΔA is 0.156, 0.136 and 0.119 in Eras 1–3 (equality p = 0.923), the same "approval still reacts to news" result as the levels model. But this model can only describe short-run changes, and its residuals remain autocorrelated (BG(12) p = 0.005): differencing a stationary, mean-reverting series throws away the level information that error correction uses (Lecture 15). The levels ADL passes the same test, so it is the preferred model.

## 12. When did the long-run link fade? Rolling 120-month windows
The common (non-interacted) ADL(1,1) is re-estimated on every 10-year window, moving one month at a time; event dummies that are all zero in a window are dropped. This does not impose our era dates.


```python
base = panel.dropna(subset=['A', 'A_l1', 'S', 'S_l1']).reset_index(drop=True)
roll = []
for i in range(0, len(base) - 120 + 1):
    w = base.iloc[i:i + 120]
    cs = [c for c in CONTROLS if w[c].sum() > 0]
    r = smf.ols('A ~ A_l1 + S + S_l1' + ''.join(' + ' + c for c in cs), w).fit(
        cov_type='HAC', cov_kwds={'maxlags': HAC_L, 'use_correction': True})
    bb, VV = r.params, r.cov_params()
    num, den = bb['S'] + bb['S_l1'], 1 - bb['A_l1']
    gr = pd.Series(0.0, index=bb.index)
    gr[['S', 'S_l1']] = 1 / den
    gr['A_l1'] = num / den ** 2
    roll.append({'end': w['month'].iloc[-1], 'end_year': w['t_year'].iloc[-1], 'lrm': num / den,
                 'se': float(np.sqrt(gr @ VV @ gr)), 'phi': bb['A_l1'], 'impact': bb['S']})
roll = pd.DataFrame(roll)
roll['lo'], roll['hi'] = roll['lrm'] - 1.96 * roll['se'], roll['lrm'] + 1.96 * roll['se']
RESULTS['rolling'] = {'windows': int(len(roll)),
                      'mean_lrm_end_by_era': {str(e): float(roll.loc[roll['end'].map(
                          dict(zip(panel['month'], panel['era']))).eq(e), 'lrm'].mean()) for e in [1, 2, 3]},
                      'share_sig_after_2010': float((roll.loc[roll['end'].ge('2010-01'), 'lo'] > 0).mean()),
                      'share_sig_before_2010': float((roll.loc[roll['end'].lt('2010-01'), 'lo'] > 0).mean())}
print(roll.iloc[::24][['end', 'lrm', 'se', 'phi', 'impact']].round(3).to_string(index=False))
print(json.dumps(RESULTS['rolling'], indent=1))

fig, ax = plt.subplots(figsize=(8, 3.6))
ax.fill_between(roll['end_year'], roll['lo'].clip(-1, 2.5), roll['hi'].clip(-1, 2.5), color='#305C96', alpha=0.15, lw=0)
ax.plot(roll['end_year'], roll['lrm'], color='#101070', lw=1.5)
ax.axhline(0, color='0.5', lw=0.8)
for x in [1993, 2009]:
    ax.axvline(x, color='0.7', lw=0.8)
ax.set_ylim(-1, 2.5)
ax.set_xlabel('End of 120-month window')
ax.set_ylabel('Long-run multiplier (pp per index point)')
for side in ['top', 'right']:
    ax.spines[side].set_visible(False)
fig.tight_layout()
fig.savefig(OUT / 'fig_rolling.png', dpi=160)
plt.show()
```

        end   lrm    se   phi  impact
    1988-03 0.607 0.182 0.828   0.095
    1990-04 0.951 0.237 0.887   0.194
    1992-04 0.877 0.291 0.875   0.041
    1994-05 1.043 0.461 0.878   0.185
    1996-05 0.990 0.545 0.891   0.177
    1998-05 0.866 0.397 0.887   0.205
    2000-05 0.533 0.243 0.862   0.197
    2002-07 0.555 0.171 0.787   0.174
    2004-07 0.402 0.210 0.802   0.046
    2006-07 0.634 0.250 0.828   0.113
    2008-07 0.717 0.154 0.886   0.054
    2010-08 0.432 0.169 0.896   0.035
    2012-08 0.066 0.184 0.917   0.139
    2014-08 0.112 0.268 0.942   0.122
    2016-08 0.424 0.280 0.954   0.111
    2018-09 0.613 0.533 0.968   0.136
    2020-09 0.121 0.190 0.904   0.094
    2022-11 0.198 0.166 0.899   0.080
    2024-11 0.173 0.108 0.863   0.096
    {
     "windows": 445,
     "mean_lrm_end_by_era": {
      "1": 0.7438832863864602,
      "2": 0.7393751364697962,
      "3": 0.24602960598462498
     },
     "share_sig_after_2010": 0.06914893617021277,
     "share_sig_before_2010": 0.8015564202334631
    }


### Interpretation: rolling windows
Across 445 ten-year windows, the long-run multiplier averages 0.74 for windows ending in Era 1, 0.74 for windows ending in Era 2 and 0.25 for windows ending in Era 3. Its 95% interval excludes zero in 80% of windows ending before 2010 but only 7% of windows ending after. The decline is gradual rather than a single break. A temporary rise for windows ending around 2016–2018 coincides with windows that still contain 2008, when sentiment and George W. Bush's approval fell together. The rolling estimates do not depend on our era dates and support the era comparison.

## 13. Polarisation, time and what the eras can and cannot tell us
Elite polarisation rises almost every Congress, so it is nearly a linear time trend. Era differences are therefore differences between periods, not effects of polarisation.


```python
trend = np.arange(len(panel))
pol = {'corr_P_trend': float(np.corrcoef(panel['P'], trend)[0, 1]),
       'P_by_era': {str(e): float(panel.loc[panel['era'].eq(e), 'P'].mean()) for e in ERAS},
       'P_first': float(panel['P'].iloc[0]), 'P_last': float(panel['P'].iloc[-1]),
       'tercile_cuts': [float(x) for x in panel['P'].quantile([1 / 3, 2 / 3])],
       'polls_per_month': {'2009-2018': float(panel.loc[panel['month'].between('2009-01', '2018-12'), 'polls'].mean()),
                           '2019-2025': float(panel.loc[panel['month'].between('2019-01', '2025-12'), 'polls'].mean()),
                           '1978-1992': float(panel.loc[panel['month'].between('1978-01', '1992-12'), 'polls'].mean())}}
RESULTS['polarisation'] = pol
print(json.dumps(pol, indent=1))
```

    {
     "corr_P_trend": 0.9860016339830278,
     "P_by_era": {
      "1": 0.6188334666666667,
      "2": 0.720516125,
      "3": 0.8433004705882352
     },
     "P_first": 0.580875,
     "P_last": 0.916551,
     "tercile_cuts": [
      0.669381,
      0.7551415
     ],
     "polls_per_month": {
      "2009-2018": 4.283333333333333,
      "2019-2025": 1.1904761904761905,
      "1978-1992": 1.7444444444444445
     }
    }


### Interpretation: polarisation is almost a time trend
Elite polarisation rises from 0.581 to 0.917, and its correlation with a linear time trend is **0.986**. Era means are 0.619, 0.721 and 0.843. Exact tercile cut-offs (0.669, 0.755) fall in January 1995 and January 2011; the proposal's dates move each boundary to the nearest inauguration so that no presidency is split, and the robustness table shows the exact dates give the same answer.

With one polarisation path we cannot separate polarisation from anything else that trended over these decades: the media environment, the fall in Gallup poll frequency in our data (about 4.3 polls a month in 2009–2018 versus 1.2 in 2019–2025), increasingly partisan sentiment itself, and the specific presidents and shocks in each era. Our result is that **the long-run approval–sentiment link weakened in the most polarised era**, not that polarisation caused the weakening.

## 14. Export numbers and figure data for the slides


```python
def to_builtin(x):
    if isinstance(x, dict):
        return {str(k): to_builtin(v) for k, v in x.items()}
    if isinstance(x, (list, tuple)):
        return [to_builtin(v) for v in x]
    if isinstance(x, (np.floating, float)):
        return None if np.isnan(x) else float(x)
    if isinstance(x, (np.integer, int)) and not isinstance(x, bool):
        return int(x)
    if isinstance(x, (np.bool_, bool)):
        return bool(x)
    return x


(OUT / 'results_p2.json').write_text(json.dumps(to_builtin(RESULTS), indent=1))
panel[['month', 't_year', 'era', 'admin', 'A', 'S', 'P', 'polls', 'interp']].to_csv(OUT / 'panel_p2.csv', index=False)
roll.to_csv(OUT / 'rolling_lrm.csv', index=False)
for e in ERAS:
    dm[e].to_csv(OUT / f'multipliers_era{e}.csv', index=False)
print('Saved:', sorted(p.name for p in OUT.iterdir()))
```

    Saved: ['fig_multipliers.png', 'fig_resid_acf.png', 'fig_rolling.png', 'fig_series.png', 'multipliers_era1.csv', 'multipliers_era2.csv', 'multipliers_era3.csv', 'panel_p2.csv', 'results_p2.json', 'results_pass1.json', 'results_pass2.json', 'rolling_lrm.csv']


## Summary for the slides
1. **Data.** 573 months of Gallup approval (1978–2025) and Michigan sentiment, three eras of rising elite polarisation (P = 0.62, 0.72, 0.84).
2. **Pre-estimation.** Both series are persistent but I(0) over the full sample (ADF), with approval stationary around administration means; Engle–Granger outcomes do not track the strength of the relationship, so we do not rely on them.
3. **Model.** One ADL(1,1)/ECM with every dynamic coefficient era-specific, event controls, Newey–West (L = 6) inference; BG(1, 6, 12) find no remaining serial correlation.
4. **Answer.** The impact of sentiment is unchanged across eras (p = 0.888), but the long-run response falls from 0.80 and 0.70 to 0.16 points per index point (equality χ²(2) = 16.6, p < 0.001; Era 3 − Era 1 = -0.64, p = 0.012). Approval still reacts to economic news but no longer settles at a level set by the economy.
5. **Robustness.** Same pattern in all 11 alternative specifications that keep the event controls, in a first-difference check of the impact effect and in rolling ten-year windows.
6. **Caveat.** Polarisation is almost a time trend (r = 0.986); the eras differ in many other ways, so we document a weaker link in the most polarised era, not a causal effect of polarisation.
