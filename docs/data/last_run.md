# Last run

- UTC: 2026-12-01T19:45:26Z
- Trigger: schedule

```
month 2026-10
  network/parse error JSONDecodeError('Expecting value: line 1 column 1 (char 0)'), waiting 10s (1/6)
  network/parse error JSONDecodeError('Expecting value: line 1 column 1 (char 0)'), waiting 20s (2/6)
  network/parse error JSONDecodeError('Expecting value: line 1 column 1 (char 0)'), waiting 40s (3/6)
  network/parse error JSONDecodeError('Expecting value: line 1 column 1 (char 0)'), waiting 80s (4/6)
  network/parse error JSONDecodeError('Expecting value: line 1 column 1 (char 0)'), waiting 160s (5/6)
  network/parse error JSONDecodeError('Expecting value: line 1 column 1 (char 0)'), waiting 300s (6/6)
Traceback (most recent call last):
  File "/home/runner/work/appointed-data/appointed-data/pipeline/build.py", line 635, in <module>
    main()
  File "/home/runner/work/appointed-data/appointed-data/pipeline/build.py", line 607, in main
    rows, totals, geo = fetch_month(ms, me, geo)
                        ^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/appointed-data/appointed-data/pipeline/build.py", line 216, in fetch_month
    ents, t = entries_of(http(GAZETTE + "?" + urllib.parse.urlencode(q)))
                         ^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
  File "/home/runner/work/appointed-data/appointed-data/pipeline/build.py", line 103, in http
    raise RuntimeError(f"giving up on {url}")
RuntimeError: giving up on https://www.thegazette.co.uk/all-notices/notice/data.json?noticetypes=2410&edition=London&start-publish-date=2026-10-01&end-publish-date=2026-10-31&results-page-size=100&results-page=1&sort-by=oldest-date
official: company-insolvencies-october-2026, 82 months; reconciled 246 component-months
  ADM: {'months_compared_since_apr_2022': 55, 'ratio_mean': 1.022, 'ratio_sd': 0.16, 'ratio_min': 0.665, 'ratio_max': 1.495, 'share_of_months_within_10pct_of_mean': 0.545, 'corr_monthly_changes': 0.643, 'corr_3month_changes': 0.786, 'latest_month': '2026-10', 'latest_ratio': 1.124}
  CVL: {'months_compared_since_apr_2022': 55, 'ratio_mean': 1.022, 'ratio_sd': 0.107, 'ratio_min': 0.756, 'ratio_max': 1.281, 'share_of_months_within_10pct_of_mean': 0.691, 'corr_monthly_changes': 0.477, 'corr_3month_changes': 0.558, 'latest_month': '2026-10', 'latest_ratio': 1.141}
  WUO: {'months_compared_since_apr_2022': 55, 'ratio_mean': 1.006, 'ratio_sd': 0.229, 'ratio_min': 0.203, 'ratio_max': 1.447, 'share_of_months_within_10pct_of_mean': 0.364, 'corr_monthly_changes': 0.168, 'corr_3month_changes': 0.248, 'latest_month': '2026-10', 'latest_ratio': 0.836}
charts: regional map for week starting 2026-11-16
```
