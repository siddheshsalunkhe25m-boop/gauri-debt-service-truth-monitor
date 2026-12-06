## Cohort coverage and event rates (universe, cohorts 2017-2024)

|   cohort |   n |   any_new |   icr_fall |   new_loss |   drawdown50 |
|---------:|----:|----------:|-----------:|-----------:|-------------:|
|     2017 | 135 |     0.244 |      0.198 |      0.041 |        0.152 |
|     2018 | 136 |     0.485 |      0.253 |      0.098 |        0.45  |
|     2019 | 137 |     0.38  |      0.273 |      0.129 |        0.311 |
|     2020 | 146 |     0.192 |      0.16  |      0.082 |        0.059 |
|     2021 | 147 |     0.205 |      0.121 |      0.054 |        0.138 |
|     2022 | 147 |     0.199 |      0.239 |      0.045 |        0.043 |
|     2023 | 147 |     0.177 |      0.196 |      0.029 |        0.043 |
|     2024 | 147 |     0.177 |      0.119 |      0.007 |        0.116 |

## AUC by outcome and risk score (company-cluster bootstrap 95% CI)

| outcome       | risk_score                       |   n_obs |   n_events |   auc |   auc_lo95 |   auc_hi95 |   rts_minus_this_auc |   gap_lo95 |   gap_hi95 |
|:--------------|:---------------------------------|--------:|-----------:|------:|-----------:|-----------:|---------------------:|-----------:|-----------:|
| any_new_event | RTS-3 (100 - score)              |    1140 |        290 | 0.637 |      0.588 |      0.677 |                      |            |            |
| any_new_event | Naive DSCR (reported CFO)        |    1140 |        290 | 0.611 |      0.552 |      0.661 |                0.026 |     -0.003 |      0.06  |
| any_new_event | Interest cover (EBITDA/interest) |    1140 |        290 | 0.513 |      0.454 |      0.569 |                0.125 |      0.056 |      0.192 |
| any_new_event | Debt / EBITDA                    |    1140 |        290 | 0.689 |      0.64  |      0.729 |               -0.051 |     -0.093 |     -0.009 |
| any_event     | RTS-3 (100 - score)              |    1142 |        323 | 0.671 |      0.623 |      0.709 |                      |            |            |
| any_event     | Naive DSCR (reported CFO)        |    1142 |        323 | 0.634 |      0.578 |      0.688 |                0.037 |      0.006 |      0.072 |
| any_event     | Interest cover (EBITDA/interest) |    1142 |        323 | 0.528 |      0.47  |      0.588 |                0.143 |      0.079 |      0.212 |
| any_event     | Debt / EBITDA                    |    1142 |        323 | 0.725 |      0.675 |      0.771 |               -0.054 |     -0.095 |     -0.012 |
| icr_fall      | RTS-3 (100 - score)              |     756 |        145 | 0.479 |      0.398 |      0.552 |                      |            |            |
| icr_fall      | Naive DSCR (reported CFO)        |     756 |        145 | 0.503 |      0.424 |      0.579 |               -0.024 |     -0.067 |      0.015 |
| icr_fall      | Interest cover (EBITDA/interest) |     756 |        145 | 0.552 |      0.476 |      0.62  |               -0.073 |     -0.151 |      0.001 |
| icr_fall      | Debt / EBITDA                    |     756 |        145 | 0.525 |      0.451 |      0.601 |               -0.046 |     -0.102 |      0.012 |
| new_loss      | RTS-3 (100 - score)              |    1029 |         61 | 0.675 |      0.59  |      0.75  |                      |            |            |
| new_loss      | Naive DSCR (reported CFO)        |    1029 |         61 | 0.688 |      0.595 |      0.779 |               -0.014 |     -0.07  |      0.047 |
| new_loss      | Interest cover (EBITDA/interest) |    1029 |         61 | 0.491 |      0.374 |      0.612 |                0.184 |      0.034 |      0.338 |
| new_loss      | Debt / EBITDA                    |    1029 |         61 | 0.719 |      0.615 |      0.806 |               -0.044 |     -0.141 |      0.059 |
| loss          | RTS-3 (100 - score)              |    1140 |        130 | 0.717 |      0.657 |      0.779 |                      |            |            |
| loss          | Naive DSCR (reported CFO)        |    1140 |        130 | 0.692 |      0.611 |      0.771 |                0.024 |     -0.044 |      0.089 |
| loss          | Interest cover (EBITDA/interest) |    1140 |        130 | 0.538 |      0.426 |      0.644 |                0.178 |      0.086 |      0.3   |
| loss          | Debt / EBITDA                    |    1140 |        130 | 0.813 |      0.733 |      0.883 |               -0.096 |     -0.176 |     -0.015 |
| drawdown50    | RTS-3 (100 - score)              |    1083 |        174 | 0.624 |      0.576 |      0.675 |                      |            |            |
| drawdown50    | Naive DSCR (reported CFO)        |    1083 |        174 | 0.586 |      0.525 |      0.647 |                0.038 |     -0     |      0.083 |
| drawdown50    | Interest cover (EBITDA/interest) |    1083 |        174 | 0.518 |      0.459 |      0.575 |                0.106 |      0.035 |      0.184 |
| drawdown50    | Debt / EBITDA                    |    1083 |        174 | 0.662 |      0.606 |      0.721 |               -0.037 |     -0.093 |      0.022 |
| icr_below_2   | RTS-3 (100 - score)              |     977 |         51 | 0.739 |      0.611 |      0.842 |                      |            |            |
| icr_below_2   | Naive DSCR (reported CFO)        |     977 |         51 | 0.718 |      0.603 |      0.808 |                0.021 |     -0.049 |      0.096 |
| icr_below_2   | Interest cover (EBITDA/interest) |     977 |         51 | 0.505 |      0.389 |      0.627 |                0.234 |      0.075 |      0.393 |
| icr_below_2   | Debt / EBITDA                    |     977 |         51 | 0.787 |      0.684 |      0.861 |               -0.047 |     -0.143 |      0.043 |

## Event rates by RTS class

| rts_class   |   n |   events |   rate | outcome       |
|:------------|----:|---------:|-------:|:--------------|
| Escalate    | 537 |      181 |  0.337 | any_new_event |
| Safe        | 252 |       30 |  0.119 | any_new_event |
| Watch       | 351 |       79 |  0.225 | any_new_event |
| Escalate    | 538 |      211 |  0.392 | any_event     |
| Safe        | 252 |       31 |  0.123 | any_event     |
| Watch       | 352 |       81 |  0.23  | any_event     |
| Escalate    | 487 |       89 |  0.183 | icr_fall      |
| Safe        |  60 |       13 |  0.217 | icr_fall      |
| Watch       | 209 |       43 |  0.206 | icr_fall      |
| Escalate    | 445 |       43 |  0.097 | new_loss      |
| Safe        | 246 |        5 |  0.02  | new_loss      |
| Watch       | 338 |       13 |  0.038 | new_loss      |
| Escalate    | 538 |      101 |  0.188 | loss          |
| Safe        | 252 |       10 |  0.04  | loss          |
| Watch       | 350 |       19 |  0.054 | loss          |
| Escalate    | 502 |      109 |  0.217 | drawdown50    |
| Safe        | 244 |       19 |  0.078 | drawdown50    |
| Watch       | 337 |       46 |  0.136 | drawdown50    |
| Escalate    | 404 |       39 |  0.097 | icr_below_2   |
| Safe        | 233 |        5 |  0.021 | icr_below_2   |
| Watch       | 340 |        7 |  0.021 | icr_below_2   |

## Event rates by Minsky state

| minsky_state   |   n |   events |   rate | outcome       |
|:---------------|----:|---------:|-------:|:--------------|
| Hedge          | 650 |      126 |  0.194 | any_new_event |
| Ponzi          | 215 |       91 |  0.423 | any_new_event |
| Speculative    | 275 |       73 |  0.265 | any_new_event |
| Hedge          | 651 |      129 |  0.198 | any_event     |
| Ponzi          | 216 |      114 |  0.528 | any_event     |
| Speculative    | 275 |       80 |  0.291 | any_event     |
| Hedge          | 318 |       64 |  0.201 | icr_fall      |
| Ponzi          | 191 |       45 |  0.236 | icr_fall      |
| Speculative    | 247 |       36 |  0.146 | icr_fall      |
| Hedge          | 626 |       23 |  0.037 | new_loss      |
| Ponzi          | 159 |       23 |  0.145 | new_loss      |
| Speculative    | 244 |       15 |  0.061 | new_loss      |
| Hedge          | 649 |       36 |  0.055 | loss          |
| Ponzi          | 216 |       66 |  0.306 | loss          |
| Speculative    | 275 |       28 |  0.102 | loss          |
| Hedge          | 626 |       73 |  0.117 | drawdown50    |
| Ponzi          | 187 |       61 |  0.326 | drawdown50    |
| Speculative    | 270 |       40 |  0.148 | drawdown50    |
| Hedge          | 610 |       14 |  0.023 | icr_below_2   |
| Ponzi          | 128 |       23 |  0.18  | icr_below_2   |
| Speculative    | 239 |       14 |  0.059 | icr_below_2   |

## Event rates: migrated down into Speculative/Ponzi (1) vs not (0)

|   migrated_down |   n |   events |   rate | outcome       |
|----------------:|----:|---------:|-------:|:--------------|
|               0 | 920 |      214 |  0.233 | any_new_event |
|               1 | 220 |       76 |  0.345 | any_new_event |
|               0 | 922 |      232 |  0.252 | any_event     |
|               1 | 220 |       91 |  0.414 | any_event     |
|               0 | 571 |      107 |  0.187 | icr_fall      |
|               1 | 185 |       38 |  0.205 | icr_fall      |
|               0 | 844 |       41 |  0.049 | new_loss      |
|               1 | 185 |       20 |  0.108 | new_loss      |
|               0 | 920 |       86 |  0.093 | loss          |
|               1 | 220 |       44 |  0.2   | loss          |
|               0 | 879 |      125 |  0.142 | drawdown50    |
|               1 | 204 |       49 |  0.24  | drawdown50    |
|               0 | 803 |       32 |  0.04  | icr_below_2   |
|               1 | 174 |       19 |  0.109 | icr_below_2   |

## AUC by cohort

|   cohort | outcome       |   n |   events |   auc_rts3 |   auc_naive_dscr |
|---------:|:--------------|----:|---------:|-----------:|-----------------:|
|     2017 | any_new_event | 135 |       33 |      0.73  |            0.638 |
|     2018 | any_new_event | 136 |       66 |      0.621 |            0.633 |
|     2019 | any_new_event | 137 |       52 |      0.675 |            0.691 |
|     2020 | any_new_event | 146 |       28 |      0.716 |            0.684 |
|     2021 | any_new_event | 146 |       30 |      0.64  |            0.644 |
|     2022 | any_new_event | 146 |       29 |      0.686 |            0.675 |
|     2023 | any_new_event | 147 |       26 |      0.489 |            0.46  |
|     2024 | any_new_event | 147 |       26 |      0.572 |            0.546 |
|     2017 | icr_fall      |  86 |       17 |      0.483 |            0.407 |
|     2018 | icr_fall      |  87 |       22 |      0.49  |            0.464 |
|     2019 | icr_fall      |  88 |       24 |      0.546 |            0.624 |
|     2020 | icr_fall      | 106 |       17 |      0.54  |            0.645 |
|     2021 | icr_fall      |  99 |       12 |      0.368 |            0.513 |
|     2022 | icr_fall      |  92 |       22 |      0.456 |            0.486 |
|     2023 | icr_fall      |  97 |       19 |      0.393 |            0.367 |
|     2024 | icr_fall      | 101 |       12 |      0.441 |            0.505 |
|     2017 | new_loss      | 123 |        5 |      0.737 |            0.785 |
|     2018 | new_loss      | 123 |       12 |      0.515 |            0.56  |
|     2019 | new_loss      | 124 |       16 |      0.677 |            0.692 |
|     2020 | new_loss      | 122 |       10 |      0.891 |            0.879 |
|     2021 | new_loss      | 130 |        7 |      0.564 |            0.638 |
|     2022 | new_loss      | 133 |        6 |      0.638 |            0.618 |
|     2023 | new_loss      | 136 |        4 |      0.644 |            0.731 |
|     2024 | new_loss      | 138 |        1 |      0.679 |            0.555 |
|     2017 | drawdown50    | 125 |       19 |      0.744 |            0.633 |
|     2018 | drawdown50    | 129 |       58 |      0.615 |            0.643 |
|     2019 | drawdown50    | 132 |       41 |      0.664 |            0.704 |
|     2020 | drawdown50    | 135 |        8 |      0.718 |            0.515 |
|     2021 | drawdown50    | 138 |       19 |      0.655 |            0.614 |
|     2022 | drawdown50    | 138 |        6 |      0.805 |            0.764 |
|     2023 | drawdown50    | 139 |        6 |      0.309 |            0.312 |
|     2024 | drawdown50    | 147 |       17 |      0.572 |            0.509 |

## Event rate by RTS quintile within cohort (1 = lowest RTS)

|   q |   n |   rate | outcome       |
|----:|----:|-------:|:--------------|
|   1 | 233 |  0.403 | any_new_event |
|   2 | 226 |  0.274 | any_new_event |
|   3 | 226 |  0.283 | any_new_event |
|   4 | 226 |  0.186 | any_new_event |
|   5 | 229 |  0.122 | any_new_event |
|   1 | 156 |  0.186 | icr_fall      |
|   2 | 149 |  0.174 | icr_fall      |
|   3 | 149 |  0.161 | icr_fall      |
|   4 | 149 |  0.221 | icr_fall      |
|   5 | 153 |  0.216 | icr_fall      |
|   1 | 209 |  0.1   | new_loss      |
|   2 | 203 |  0.094 | new_loss      |
|   3 | 206 |  0.063 | new_loss      |
|   4 | 203 |  0.02  | new_loss      |
|   5 | 208 |  0.019 | new_loss      |
|   1 | 219 |  0.274 | drawdown50    |
|   2 | 215 |  0.167 | drawdown50    |
|   3 | 215 |  0.153 | drawdown50    |
|   4 | 215 |  0.112 | drawdown50    |
|   5 | 219 |  0.096 | drawdown50    |

## Augmented sample (universe + case companies), any_new_event

| outcome       | risk_score                       |   n_obs |   n_events |   auc |   auc_lo95 |   auc_hi95 |   rts_minus_this_auc |   gap_lo95 |   gap_hi95 |
|:--------------|:---------------------------------|--------:|-----------:|------:|-----------:|-----------:|---------------------:|-----------:|-----------:|
| any_new_event | RTS-3 (100 - score)              |    1178 |        319 | 0.636 |      0.587 |      0.69  |                      |            |            |
| any_new_event | Naive DSCR (reported CFO)        |    1178 |        319 | 0.613 |      0.564 |      0.664 |                0.024 |     -0.002 |      0.057 |
| any_new_event | Interest cover (EBITDA/interest) |    1178 |        319 | 0.503 |      0.457 |      0.554 |                0.133 |      0.067 |      0.202 |
| any_new_event | Debt / EBITDA                    |    1178 |        319 | 0.695 |      0.649 |      0.747 |               -0.058 |     -0.104 |     -0.019 |

## Leakage test (future values scrambled; scores must not move)

|   cohort |   n_scored |   n_future_values_scrambled |   max_abs_score_change | classes_identical   | passed   |
|---------:|-----------:|----------------------------:|-----------------------:|:--------------------|:---------|
|     2017 |        140 |                      123067 |                      0 | True                | True     |
|     2018 |        141 |                      113255 |                      0 | True                | True     |
|     2019 |        142 |                      103359 |                      0 | True                | True     |
|     2020 |        151 |                       92924 |                      0 | True                | True     |
|     2021 |        152 |                       82398 |                      0 | True                | True     |
|     2022 |        152 |                       71820 |                      0 | True                | True     |
|     2023 |        152 |                       61283 |                      0 | True                | True     |
|     2024 |        152 |                       45982 |                      0 | True                | True     |

## Breach Clock out-of-sample (as of 15 Nov 2025 -> next 4 quarters)

|   n_simulated |   n_already_in_breach |   persistence_already_in_breach |   insufficient |   realised_rate |   mean_p_base |   mean_p_stress |   brier_base |   brier_climatology |   auc_base |   auc_stress |   n_events |
|--------------:|----------------------:|--------------------------------:|---------------:|----------------:|--------------:|----------------:|-------------:|--------------------:|-----------:|-------------:|-----------:|
|           127 |                    20 |                               1 |              4 |           0.039 |         0.037 |           0.101 |        0.039 |               0.038 |      0.775 |        0.959 |          5 |

## Case studies: did RTS flag before the event?

| case       | peer       | event                                                                                                                                                          | event_date   |   pre_event_cohorts_scored | first_watch_or_escalate_asof   | first_escalate_asof   | last_pre_event_class   |   last_pre_event_rts | last_pre_event_state   | peer_last_pre_event_class   |   peer_last_pre_event_rts | peer_ever_flagged_pre_event   |
|:-----------|:-----------|:---------------------------------------------------------------------------------------------------------------------------------------------------------------|:-------------|---------------------------:|:-------------------------------|:----------------------|:-----------------------|---------------------:|:-----------------------|:----------------------------|--------------------------:|:------------------------------|
| COFFEEDAY  | JUBLFOOD   | Defaults to lenders from early 2019; founder's death Jul 2019 (Business Standard); SEBI later found ~Rs 3,535 Cr moved to promoter entity MACEL (Sessions 7-8) | 2019-01-31   |                          3 | 2016-06-30                     | 2016-06-30            | Escalate               |               15.625 | Speculative            | Watch                       |                    96.094 | True                          |
| ZEEL       | SUNTV      | Share price fell ~30% in a day on 25 Jan 2019 on promoter-pledge fears (Business Standard, BloombergQuint)                                                     | 2019-01-25   |                          3 | 2017-06-30                     | 2017-06-30            | Escalate               |               24.926 | Ponzi                  | Watch                       |                    65.817 | True                          |
| RCOM       | BHARTIARTL | Ericsson's insolvency petition for unpaid dues (Sep 2017); NCLT admission May 2018; CIRP from Jun 2019                                                         | 2017-09-30   |                          2 | 2016-06-30                     | 2016-06-30            | Escalate               |                0     | Ponzi                  | Watch                       |                    92.883 | True                          |
| JETAIRWAYS | INDIGO     | First debt default (31 Dec 2018); operations suspended 17 Apr 2019 (AP, Reuters)                                                                               | 2018-12-31   |                          3 | 2016-06-30                     | 2016-06-30            | Escalate               |               30.142 | Speculative            | Safe                        |                    96.094 | False                         |

## Case study paths

| case       | role     | symbol     |   cohort | latest_fy   |     rts | rts_class   | minsky_state   | migration     |   fa_dscr_3y |   naive_dscr_3y |   refi_dependence_3y |   loss |   max_drawdown_24m |
|:-----------|:---------|:-----------|---------:|:------------|--------:|:------------|:---------------|:--------------|-------------:|----------------:|---------------------:|-------:|-------------------:|
| COFFEEDAY  | stressed | COFFEEDAY  |     2016 | 2016-03-31  |  68.75  | Escalate    | Ponzi          | deteriorating |        3.094 |          24.594 |                0     |      0 |              0.243 |
| COFFEEDAY  | stressed | COFFEEDAY  |     2017 | 2017-03-31  |  94.896 | Watch       | Hedge          | improving     |        2.222 |          18.333 |                0     |      0 |              0.38  |
| COFFEEDAY  | stressed | COFFEEDAY  |     2018 | 2018-03-31  |  15.625 | Escalate    | Speculative    | stable        |        0.021 |           0.421 |                1.156 |      0 |              0.953 |
| COFFEEDAY  | stressed | COFFEEDAY  |     2019 | 2019-03-31  |   0     | Escalate    | Ponzi          | deteriorating |        0.006 |           0.146 |                1.278 |      1 |                    |
| COFFEEDAY  | stressed | COFFEEDAY  |     2020 | 2020-03-31  |   3.653 | Escalate    | Ponzi          | deteriorating |       -0.237 |           0.112 |                0.854 |      1 |                    |
| COFFEEDAY  | stressed | COFFEEDAY  |     2021 | 2021-03-31  |  36.996 | Escalate    | Hedge          | improving     |       -0.308 |           0.099 |                0.77  |      1 |              0.628 |
| COFFEEDAY  | stressed | COFFEEDAY  |     2022 | 2022-03-31  |  22.185 | Escalate    | Ponzi          | deteriorating |       -0.639 |           0.164 |                0.113 |      1 |              0.55  |
| COFFEEDAY  | stressed | COFFEEDAY  |     2023 | 2023-03-31  |  28.229 | Escalate    | Speculative    | stable        |       -0.321 |          99     |                0.496 |      1 |              0.689 |
| COFFEEDAY  | stressed | COFFEEDAY  |     2024 | 2024-03-31  |  27.579 | Escalate    | Speculative    | stable        |        0.08  |           0.912 |                0.522 |      1 |              0.613 |
| COFFEEDAY  | stressed | COFFEEDAY  |     2025 | 2025-03-31  |  26.309 | Escalate    | Speculative    | stable        |        0.2   |           1.221 |                0.573 |      0 |                    |
| COFFEEDAY  | stressed | COFFEEDAY  |     2026 | 2026-03-31  |  17.334 | Escalate    | Ponzi          | deteriorating |       -0.018 |           0.795 |                0.307 |        |                    |
| COFFEEDAY  | peer     | JUBLFOOD   |     2016 | 2016-03-31  |  96.094 | Safe        | Hedge          | stable        |              |          99     |                0     |      0 |              0.36  |
| COFFEEDAY  | peer     | JUBLFOOD   |     2017 | 2017-03-31  |  96.094 | Safe        | Hedge          | stable        |       33.743 |         115.333 |                0     |      0 |              0.319 |
| COFFEEDAY  | peer     | JUBLFOOD   |     2018 | 2018-03-31  |  96.094 | Watch       | Hedge          | stable        |       43.221 |          63.462 |                0     |      0 |              0.319 |
| COFFEEDAY  | peer     | JUBLFOOD   |     2019 | 2019-03-31  |  96.094 | Safe        | Hedge          | stable        |       25.176 |          26.59  |                0     |      0 |              0.318 |
| COFFEEDAY  | peer     | JUBLFOOD   |     2020 | 2020-03-31  |  96.094 | Safe        | Hedge          | stable        |        6.396 |          20.013 |                0     |      0 |              0.461 |
| COFFEEDAY  | peer     | JUBLFOOD   |     2021 | 2021-03-31  |  96.094 | Watch       | Hedge          | stable        |        3.869 |          99     |                0     |      0 |              0.516 |
| COFFEEDAY  | peer     | JUBLFOOD   |     2022 | 2022-03-31  |  90.13  | Safe        | Hedge          | stable        |        3.501 |          99     |                0.239 |      0 |              0.319 |
| COFFEEDAY  | peer     | JUBLFOOD   |     2023 | 2023-03-31  |  87.429 | Safe        | Hedge          | stable        |        3.826 |          99     |                0.347 |      0 |              0.251 |
| COFFEEDAY  | peer     | JUBLFOOD   |     2024 | 2024-03-31  |  71.094 | Watch       | Hedge          | stable        |        3.09  |          99     |                1.88  |      0 |              0.448 |
| COFFEEDAY  | peer     | JUBLFOOD   |     2025 | 2025-03-31  |  69.141 | Watch       | Hedge          | stable        |        2.702 |          99     |                1.428 |      0 |                    |
| COFFEEDAY  | peer     | JUBLFOOD   |     2026 | 2026-03-31  |  67.783 | Watch       | Hedge          | stable        |        2.496 |          99     |                1.216 |        |                    |
| ZEEL       | stressed | ZEEL       |     2016 | 2016-03-31  |  95.946 | Safe        | Hedge          | stable        |        4.254 |           4.178 |                0.006 |      0 |              0.232 |
| ZEEL       | stressed | ZEEL       |     2017 | 2017-03-31  |  54.327 | Escalate    | Ponzi          | deteriorating |        1.457 |           4.795 |                0.007 |      0 |              0.47  |
| ZEEL       | stressed | ZEEL       |     2018 | 2018-03-31  |  24.926 | Escalate    | Ponzi          | deteriorating |       -0.475 |           3.006 |                0.003 |      0 |              0.772 |
| ZEEL       | stressed | ZEEL       |     2019 | 2019-03-31  |  24.848 | Escalate    | Ponzi          | deteriorating |       -2.31  |           2.167 |                0.006 |      0 |              0.692 |
| ZEEL       | stressed | ZEEL       |     2020 | 2020-03-31  |  28.805 | Escalate    | Ponzi          | stable        |       -0.884 |           1.347 |                0.004 |      0 |              0.421 |
| ZEEL       | stressed | ZEEL       |     2021 | 2021-03-31  |  99.695 | Safe        | Hedge          | improving     |        3.397 |           7.406 |                0.012 |      0 |              0.524 |
| ZEEL       | stressed | ZEEL       |     2022 | 2022-03-31  |  99.712 | Safe        | Hedge          | improving     |        6.772 |          12.224 |                0.012 |      0 |              0.536 |
| ZEEL       | stressed | ZEEL       |     2023 | 2023-03-31  |  67.454 | Escalate    | Ponzi          | deteriorating |       11.767 |          57.559 |                0.052 |      0 |              0.671 |
| ZEEL       | stressed | ZEEL       |     2024 | 2024-03-31  |  99.111 | Watch       | Hedge          | improving     |        3.278 |          13.53  |                0.036 |      0 |              0.532 |
| ZEEL       | stressed | ZEEL       |     2025 | 2025-03-31  |  84.795 | Safe        | Hedge          | improving     |        4.946 |          13.36  |                0.608 |      0 |                    |
| ZEEL       | stressed | ZEEL       |     2026 | 2026-03-31  |  88.81  | Escalate    | Hedge          | improving     |        5.397 |          10.457 |                0.448 |        |                    |
| ZEEL       | peer     | SUNTV      |     2016 | 2016-03-31  |  45.282 | Watch       | Speculative    | deteriorating |        1.507 |           1.855 |                0.886 |      0 |              0.274 |
| ZEEL       | peer     | SUNTV      |     2017 | 2017-03-31  |  70.538 | Watch       | Hedge          | improving     |        1.912 |           2.193 |                0.87  |      0 |              0.531 |
| ZEEL       | peer     | SUNTV      |     2018 | 2018-03-31  |  65.817 | Watch       | Hedge          | stable        |        1.892 |           2.224 |                0.892 |      0 |              0.677 |
| ZEEL       | peer     | SUNTV      |     2019 | 2019-03-31  |  76.43  | Watch       | Hedge          | stable        |        4.944 |           5.296 |                0.787 |      0 |              0.509 |
| ZEEL       | peer     | SUNTV      |     2020 | 2020-03-31  |  76.771 | Watch       | Hedge          | stable        |        5.248 |           6.18  |                0.773 |      0 |              0.325 |
| ZEEL       | peer     | SUNTV      |     2021 | 2021-03-31  |  78.904 | Safe        | Hedge          | stable        |        5.164 |           6.514 |                0.688 |      0 |              0.325 |
| ZEEL       | peer     | SUNTV      |     2022 | 2022-03-31  |  79.777 | Safe        | Hedge          | stable        |        4.388 |           5.464 |                0.653 |      0 |              0.248 |
| ZEEL       | peer     | SUNTV      |     2023 | 2023-03-31  |  84.751 | Safe        | Hedge          | stable        |        5.826 |           6.991 |                0.454 |      0 |              0.388 |
| ZEEL       | peer     | SUNTV      |     2024 | 2024-03-31  |  86.448 | Safe        | Hedge          | stable        |        5.971 |           6.942 |                0.386 |      0 |              0.469 |
| ZEEL       | peer     | SUNTV      |     2025 | 2025-03-31  |  94.519 | Safe        | Hedge          | stable        |        7.06  |           8.548 |                0.063 |      0 |                    |
| ZEEL       | peer     | SUNTV      |     2026 | 2026-03-31  |  95.46  | Safe        | Hedge          | stable        |        6.527 |           8.101 |                0.025 |        |                    |
| RCOM       | stressed | RCOM       |     2016 | 2016-03-31  |  31.25  | Escalate    | Hedge          | improving     |        0.79  |           1.22  |                1.067 |      1 |              0.784 |
| RCOM       | stressed | RCOM       |     2017 | 2017-03-31  |   0     | Escalate    | Ponzi          | deteriorating |        0.243 |           0.833 |                1.215 |      1 |              0.963 |
| RCOM       | stressed | RCOM       |     2018 | 2018-03-31  |   0     | Escalate    | Ponzi          | deteriorating |        0.293 |           0.96  |                1.471 |      1 |              0.969 |
| RCOM       | stressed | RCOM       |     2019 | 2019-03-31  |  31.25  | Escalate    | Hedge          | improving     |       -0.653 |           0.097 |                1.382 |      1 |              0.667 |
| RCOM       | stressed | RCOM       |     2020 | 2020-03-31  |  31.25  | Escalate    | Hedge          | improving     |       -0.074 |           0.443 |                1.107 |      1 |              0.517 |
| RCOM       | stressed | RCOM       |     2021 | 2021-03-31  | 100     | Watch       | Hedge          | improving     |              |          99     |                0     |      1 |              0.744 |
| RCOM       | stressed | RCOM       |     2022 | 2022-03-31  |  96.094 | Watch       | Hedge          | stable        |              |          99     |                0     |      1 |              0.614 |
| RCOM       | stressed | RCOM       |     2023 | 2023-03-31  |  96.094 | Watch       | Hedge          | stable        |              |          99     |                0     |      1 |              0.477 |
| RCOM       | stressed | RCOM       |     2024 | 2024-03-31  |  96.094 | Watch       | Hedge          | stable        |              |          99     |                0     |      1 |              0.694 |
| RCOM       | stressed | RCOM       |     2025 | 2025-03-31  |  96.094 | Escalate    | Hedge          | stable        |              |          99     |                0     |      1 |                    |
| RCOM       | stressed | RCOM       |     2026 | 2026-03-31  |  96.094 | Escalate    | Hedge          | stable        |              |          99     |                0     |        |                    |
| RCOM       | peer     | BHARTIARTL |     2016 | 2016-03-31  |  92.883 | Safe        | Hedge          | stable        |        5.79  |          44.801 |                0.128 |      0 |              0.332 |
| RCOM       | peer     | BHARTIARTL |     2017 | 2017-03-31  |  92.883 | Watch       | Hedge          | stable        |        5.79  |          99     |                0.128 |      0 |              0.469 |
| RCOM       | peer     | BHARTIARTL |     2018 | 2018-03-31  |  96.094 | Watch       | Hedge          | stable        |              |          99     |                0     |      1 |              0.263 |
| RCOM       | peer     | BHARTIARTL |     2019 | 2019-03-31  |  11.719 | Escalate    | Speculative    | deteriorating |        0.193 |           2.629 |                1.414 |      1 |              0.323 |
| RCOM       | peer     | BHARTIARTL |     2020 | 2020-03-31  |  14.888 | Escalate    | Speculative    | deteriorating |        0.1   |           0.752 |                0.873 |      1 |              0.309 |
| RCOM       | peer     | BHARTIARTL |     2021 | 2021-03-31  |  19.725 | Escalate    | Speculative    | stable        |        0.304 |           0.672 |                0.836 |      0 |              0.155 |
| RCOM       | peer     | BHARTIARTL |     2022 | 2022-03-31  |  23.028 | Escalate    | Speculative    | stable        |        0.484 |           0.959 |                0.704 |      0 |              0.117 |
| RCOM       | peer     | BHARTIARTL |     2023 | 2023-03-31  |  55.242 | Watch       | Hedge          | improving     |        1.113 |           2.089 |                0.764 |      0 |              0.106 |
| RCOM       | peer     | BHARTIARTL |     2024 | 2024-03-31  |  73.324 | Watch       | Hedge          | improving     |        1.935 |           4.272 |                0.77  |      0 |              0.172 |
| RCOM       | peer     | BHARTIARTL |     2025 | 2025-03-31  |  73.288 | Watch       | Hedge          | stable        |        2.562 |           6.218 |                0.797 |      0 |                    |
| RCOM       | peer     | BHARTIARTL |     2026 | 2026-03-31  |  77.975 | Watch       | Hedge          | stable        |        2.366 |           4.471 |                0.558 |        |                    |
| JETAIRWAYS | stressed | JETAIRWAYS |     2016 | 2016-03-31  |  26.499 | Escalate    | Speculative    | improving     |       -0.059 |           0.502 |                0.721 |      1 |              0.602 |
| JETAIRWAYS | stressed | JETAIRWAYS |     2017 | 2017-03-31  |   9.735 | Escalate    | Ponzi          | stable        |       -0.152 |           0.413 |                0.767 |      1 |              0.922 |
| JETAIRWAYS | stressed | JETAIRWAYS |     2018 | 2018-03-31  |  30.142 | Escalate    | Speculative    | improving     |       -0.035 |           0.533 |                0.576 |      1 |              0.961 |
| JETAIRWAYS | stressed | JETAIRWAYS |     2019 | 2019-03-31  |   8.587 | Escalate    | Ponzi          | deteriorating |       -0.275 |           0.441 |                0.657 |      1 |              0.781 |
| JETAIRWAYS | stressed | JETAIRWAYS |     2020 | 2020-03-31  |   3.906 | Escalate    | Ponzi          | stable        |       -2.384 |           0.179 |                1.008 |      1 |              0.555 |
| JETAIRWAYS | stressed | JETAIRWAYS |     2021 | 2021-03-31  |   3.906 | Escalate    | Ponzi          | stable        |       -5.814 |          -0.203 |                1.108 |      1 |              0.599 |
| JETAIRWAYS | stressed | JETAIRWAYS |     2022 | 2022-03-31  |   3.906 | Escalate    | Ponzi          | stable        |      -37.366 |          -4.344 |                3.48  |      1 |              0.645 |
| JETAIRWAYS | stressed | JETAIRWAYS |     2023 | 2023-03-31  |  55.231 | Escalate    | Hedge          | improving     |      -22.101 |           0.292 |                0.041 |        |                    |
| JETAIRWAYS | stressed | JETAIRWAYS |     2024 | 2023-03-31  |  55.231 | Escalate    | Hedge          | improving     |      -22.101 |           0.292 |                0.041 |        |                    |
| JETAIRWAYS | peer     | INDIGO     |     2016 | 2016-03-31  |  96.094 | Safe        | Hedge          | stable        |        8.331 |          10.377 |                0     |      0 |              0.276 |
| JETAIRWAYS | peer     | INDIGO     |     2017 | 2017-03-31  |  96.094 | Safe        | Hedge          | stable        |        9.272 |          11.574 |                0     |      0 |              0.49  |
| JETAIRWAYS | peer     | INDIGO     |     2018 | 2018-03-31  |  96.094 | Safe        | Hedge          | stable        |       11.165 |          14.156 |                0     |      1 |              0.529 |
| JETAIRWAYS | peer     | INDIGO     |     2019 | 2019-03-31  |  94.998 | Safe        | Hedge          | stable        |        8.888 |          11.844 |                0.044 |      1 |              0.529 |
| JETAIRWAYS | peer     | INDIGO     |     2020 | 2020-03-31  |  95.313 | Safe        | Hedge          | stable        |        4.096 |          25.782 |                0.031 |      1 |              0.295 |
| JETAIRWAYS | peer     | INDIGO     |     2021 | 2021-03-31  |  11.304 | Escalate    | Ponzi          | deteriorating |        0.511 |           2.726 |                0.548 |      1 |              0.295 |
| JETAIRWAYS | peer     | INDIGO     |     2022 | 2022-03-31  |   6.152 | Escalate    | Ponzi          | deteriorating |        0.075 |           0.405 |                0.754 |      1 |              0.158 |
| JETAIRWAYS | peer     | INDIGO     |     2023 | 2023-03-31  |  39.735 | Escalate    | Hedge          | improving     |        0.169 |           0.654 |                0.661 |      0 |              0.213 |
| JETAIRWAYS | peer     | INDIGO     |     2024 | 2024-03-31  |  44.68  | Escalate    | Hedge          | improving     |        0.811 |           1.985 |                0.492 |      1 |              0.326 |
| JETAIRWAYS | peer     | INDIGO     |     2025 | 2025-03-31  |  94.396 | Safe        | Hedge          | improving     |        2.146 |          18.514 |                0     |      1 |                    |
| JETAIRWAYS | peer     | INDIGO     |     2026 | 2026-03-31  |  85.142 | Escalate    | Hedge          | stable        |        1.666 |          30.773 |                0     |        |                    |

## Sensitivity: weights

| scenario                 |   backtest_auc_any_new_event |   backtest_auc_icr_fall |   backtest_auc_new_loss |   backtest_auc_drawdown50 |   spearman_vs_base |   class_changes_vs_base |   n_safe |   n_watch |   n_escalate |   moved_to_escalate |   moved_out_of_escalate |
|:-------------------------|-----------------------------:|------------------------:|------------------------:|--------------------------:|-------------------:|------------------------:|---------:|----------:|-------------:|--------------------:|------------------------:|
| base 35/25/20/20         |                        0.637 |                   0.479 |                   0.675 |                     0.624 |              1     |                       0 |       44 |        58 |           50 |                   0 |                       0 |
| equal 25 each            |                        0.634 |                   0.478 |                   0.663 |                     0.62  |              0.993 |                       1 |       44 |        59 |           49 |                   0 |                       1 |
| DSCR-heavy 50/20/15/15   |                        0.636 |                   0.472 |                   0.68  |                     0.624 |              0.995 |                       4 |       44 |        54 |           54 |                   4 |                       0 |
| Minsky-heavy 25/40/15/20 |                        0.639 |                   0.497 |                   0.688 |                     0.629 |              0.994 |                       1 |       44 |        59 |           49 |                   0 |                       1 |
| Breach-heavy 25/20/15/40 |                        0.637 |                   0.481 |                   0.674 |                     0.625 |              0.99  |                      12 |       44 |        70 |           38 |                   0 |                      12 |
| drop FA-DSCR             |                        0.627 |                   0.508 |                   0.637 |                     0.616 |              0.936 |                      13 |       44 |        71 |           37 |                   0 |                      13 |
| drop Minsky              |                        0.625 |                   0.45  |                   0.649 |                     0.606 |              0.988 |                       7 |       44 |        51 |           57 |                   7 |                       0 |
| drop refinancing         |                        0.627 |                   0.488 |                   0.701 |                     0.624 |              0.937 |                       4 |       44 |        60 |           48 |                   1 |                       3 |
| drop Breach Clock        |                        0.637 |                   0.479 |                   0.675 |                     0.624 |              0.982 |                       5 |       44 |        53 |           55 |                   5 |                       0 |

## Sensitivity: judgement calls / proxies

| scenario                                    |   backtest_auc_any_new_event |   backtest_auc_icr_fall |   backtest_auc_new_loss |   backtest_auc_drawdown50 |   spearman_vs_base |   class_changes_vs_base |   n_safe |   n_watch |   n_escalate |   moved_to_escalate |   moved_out_of_escalate |
|:--------------------------------------------|-----------------------------:|------------------------:|------------------------:|--------------------------:|-------------------:|------------------------:|---------:|----------:|-------------:|--------------------:|------------------------:|
| base                                        |                        0.637 |                   0.479 |                   0.675 |                     0.624 |              1     |                       0 |       44 |        58 |           50 |                   0 |                       0 |
| interest add-back: always (literal formula) |                        0.628 |                   0.482 |                   0.68  |                     0.615 |              0.989 |                      10 |       48 |        60 |           44 |                   0 |                       6 |
| leases excluded from repayments             |                        0.64  |                   0.484 |                   0.677 |                     0.628 |              0.983 |                       8 |       45 |        58 |           49 |                   0 |                       1 |
| non-core: all other income                  |                        0.634 |                   0.485 |                   0.673 |                     0.617 |              0.975 |                       4 |       42 |        57 |           53 |                   3 |                       0 |
| non-core: none                              |                        0.636 |                   0.47  |                   0.673 |                     0.628 |              0.995 |                       4 |       46 |        58 |           48 |                   0 |                       2 |
| exceptional gains not deducted              |                        0.632 |                   0.477 |                   0.65  |                     0.621 |              0.998 |                       3 |       47 |        55 |           50 |                   0 |                       0 |
| payables norm 5 years                       |                        0.638 |                   0.479 |                   0.675 |                     0.626 |              0.997 |                       8 |       48 |        56 |           48 |                   0 |                       2 |
| class cut-offs 65/40                        |                        0.637 |                   0.479 |                   0.675 |                     0.624 |              1     |                       1 |       44 |        59 |           49 |                   0 |                       1 |
| class cut-offs 75/50                        |                        0.637 |                   0.479 |                   0.675 |                     0.624 |              1     |                       4 |       44 |        54 |           54 |                   4 |                       0 |

## Sensitivity: covenant thresholds (today + Breach Clock test)

|   icr_min |   debt_ebitda_max |   n_already_in_breach |   median_p_base |   share_p_base_ge_20pct |   spearman_vs_base |   class_changes_vs_base |   n_safe |   n_watch |   n_escalate |   moved_to_escalate |   moved_out_of_escalate |   bc_test_n_simulated |   bc_test_n_already_in_breach |   bc_test_persistence_already_in_breach |   bc_test_insufficient |   bc_test_realised_rate |   bc_test_mean_p_base |   bc_test_mean_p_stress |   bc_test_brier_base |   bc_test_brier_climatology |   bc_test_auc_base |   bc_test_auc_stress |   bc_test_n_events |
|----------:|------------------:|----------------------:|----------------:|------------------------:|-------------------:|------------------------:|---------:|----------:|-------------:|--------------------:|------------------------:|----------------------:|------------------------------:|----------------------------------------:|-----------------------:|------------------------:|----------------------:|------------------------:|---------------------:|----------------------------:|-------------------:|---------------------:|-------------------:|
|       1.5 |                 3 |                    27 |               0 |                   0.211 |              0.998 |                       1 |       44 |        57 |           51 |                   1 |                       0 |                   115 |                            32 |                                   1     |                      4 |                   0.035 |                 0.02  |                   0.096 |                0.026 |                       0.034 |              0.739 |                0.667 |                  4 |
|       1.5 |                 4 |                    22 |               0 |                   0.178 |              1     |                       0 |       44 |        58 |           50 |                   0 |                       0 |                   127 |                            20 |                                   1     |                      4 |                   0.039 |                 0.033 |                   0.097 |                0.035 |                       0.038 |              0.777 |                0.959 |                  5 |
|       1.5 |                 5 |                    16 |               0 |                   0.138 |              0.999 |                       3 |       44 |        61 |           47 |                   0 |                       3 |                   131 |                            16 |                                   1     |                      4 |                   0.031 |                 0.023 |                   0.079 |                0.044 |                       0.03  |              0.822 |                0.972 |                  4 |
|       2   |                 3 |                    27 |               0 |                   0.211 |              0.998 |                       1 |       44 |        57 |           51 |                   1 |                       0 |                   115 |                            32 |                                   1     |                      4 |                   0.035 |                 0.02  |                   0.096 |                0.026 |                       0.034 |              0.739 |                0.664 |                  4 |
|       2   |                 4 |                    22 |               0 |                   0.178 |              1     |                       0 |       44 |        58 |           50 |                   0 |                       0 |                   127 |                            20 |                                   1     |                      4 |                   0.039 |                 0.037 |                   0.101 |                0.038 |                       0.038 |              0.775 |                0.959 |                  5 |
|       2   |                 5 |                    16 |               0 |                   0.145 |              0.999 |                       3 |       44 |        61 |           47 |                   0 |                       3 |                   131 |                            16 |                                   1     |                      4 |                   0.031 |                 0.029 |                   0.086 |                0.05  |                       0.03  |              0.822 |                0.967 |                  4 |
|       2.5 |                 3 |                    27 |               0 |                   0.211 |              0.998 |                       1 |       44 |        57 |           51 |                   1 |                       0 |                   115 |                            32 |                                   1     |                      4 |                   0.035 |                 0.02  |                   0.098 |                0.026 |                       0.034 |              0.736 |                0.658 |                  4 |
|       2.5 |                 4 |                    22 |               0 |                   0.178 |              1     |                       0 |       44 |        58 |           50 |                   0 |                       0 |                   125 |                            22 |                                   0.909 |                      4 |                   0.04  |                 0.032 |                   0.097 |                0.035 |                       0.038 |              0.778 |                0.957 |                  5 |
|       2.5 |                 5 |                    18 |               0 |                   0.145 |              0.999 |                       3 |       44 |        61 |           47 |                   0 |                       3 |                   128 |                            19 |                                   0.895 |                      4 |                   0.031 |                 0.024 |                   0.086 |                0.04  |                       0.03  |              0.964 |                0.962 |                  4 |
|       3   |                 3 |                    27 |               0 |                   0.211 |              0.997 |                       1 |       44 |        57 |           51 |                   1 |                       0 |                   115 |                            32 |                                   1     |                      4 |                   0.035 |                 0.027 |                   0.108 |                0.031 |                       0.034 |              0.73  |                0.649 |                  4 |
|       3   |                 4 |                    23 |               0 |                   0.184 |              0.999 |                       0 |       44 |        58 |           50 |                   0 |                       0 |                   124 |                            23 |                                   1     |                      4 |                   0.04  |                 0.036 |                   0.116 |                0.036 |                       0.039 |              0.778 |                0.953 |                  5 |
|       3   |                 5 |                    19 |               0 |                   0.151 |              0.998 |                       3 |       44 |        61 |           47 |                   0 |                       3 |                   126 |                            21 |                                   1     |                      4 |                   0.024 |                 0.033 |                   0.111 |                0.033 |                       0.023 |              0.965 |                0.951 |                  3 |