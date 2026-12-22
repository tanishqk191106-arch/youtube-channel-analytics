# YouTube Channel Analytics: What Drives Views?

Analysis of 213 videos (11.1M views) from my own comedy Shorts channel.
Live dashboard: <https://public.tableau.com/authoring/Youtubechannelanalysis_17979222542860/top10videos/Dashboard%201#1>

## Tools
Python (pandas), Google Colab, Tableau Public

## Questions
1. How concentrated are views across videos?
2. Does video length affect views?
3. Do titles starting with "Wait for..." perform differently?
4. Does posting day matter?

## Key findings
- One video drives 69% of all views; top 3 = 85%. The median video gets ~3,100 views.
- 31-60s videos have the highest median views (4,927); 0-15s the lowest (2,226).
- "Wait for..." titles: median 10,251 views vs 2,703 for others (n=23 vs 190).
- Posting day is a weak signal (Sunday highest, Wednesday lowest).

## Method
Exported video data from YouTube Studio, removed the Total row and the private revenue column,
converted dates, and created features (length buckets, subscribers per 1k views).
Median is used instead of mean because one viral video skews the average.

## Limitations
- Covers only the videos in the export; Studio's channel total is higher.
- Small groups (n=17, n=23) are directional, not conclusive.
- Title pattern and format may overlap, so this is correlation, not proof.
