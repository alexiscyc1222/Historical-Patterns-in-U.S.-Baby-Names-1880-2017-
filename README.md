Question: What are the overall volume, uniqueness, and popularity patterns of baby names in the U.S. over more than a century?

Data: babynames package (Social Security Administration data, 1880–2017).

Method: Used dplyr (summarize, n_distinct, count, filter, slice_max) to calculate totals, unique names, frequency distributions, and longest streaks at #1.

Key results: Total births, number of unique names, counts of names appearing only once or exactly five times, and the longest consecutive runs at the top for each sex.

Findings: No names appear with only one birth (due to the five-birth minimum rule). A small number of names dominate the top spot for long consecutive periods, while many names appear only briefly.
