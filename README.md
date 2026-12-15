# nz-election

Data analysis of the 2020 New Zealand election polls.

The Jupyter notebook `2020 New Zealand election poll data analysis.ipynb` scrapes the opinion
polls from Wikipedia, smooths each party's trend with LOESS, extrapolates it to election day and
compares the projection with the actual result. It plots all parties and the minor parties
separately.

## Contents

- The notebook: scraping, smoothing, extrapolation and charts.
- `images/`: the charts it produces.
- `pickles/`: cached poll data and results, so the notebook can run without re-scraping
  (`load_poll_data(reload=False)`).
- `public_html/nz-election/`: a web page presenting the analysis.

## Running

Needs Jupyter, `pandas`, `numpy`, `scipy`, `matplotlib`, `requests`, `beautifulsoup4` and
`pyloess`.

```sh
jupyter notebook "2020 New Zealand election poll data analysis.ipynb"
```
