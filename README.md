# RunWave: would people buy AI-powered workout audio?

RunWave is a product concept that joins earbuds, a watch and AI help into one hands-free system for exercise. I surveyed people to learn what annoys them today, which features they value and whether they would buy it.

Solo summer research by Daksh Raichura, MS in Business Analytics, Boston University. July to August 2026.

[See the project page](https://dakshraichura.github.io/runwave.html) · [Read the paper](paper/RunWave_Research_Paper.pdf) · [Open the notebook](runwave_analysis.ipynb)

## What I found

- **Three in four were interested.** 57 of 77 people (74%) scored as interested or highly interested.
- **The basics beat the AI.** Audio quality scored highest (4.42 out of 5). The AI coach scored lowest (3.38).
- **Most would pay under $150.** 58 of 77 people (75%) chose a price below $150.
- **Liking the features goes with wanting to buy** (r = 0.47, p < 0.001). Having more problems today does not reliably do so (r = 0.18, p = 0.11).

![How people rated each feature](images/feature-ratings.png)

![Purchase interest](images/purchase-interest.png)

## How I did it

1. Ran an online survey of 49 fields. Of 78 responses, 77 gave consent and were used.
2. Turned the answers into three scores: pain points, feature preference and purchase intention. Cronbach's alpha was 0.83, 0.95 and 0.87.
3. Tested links with Pearson correlation and one-way ANOVA.

## Limits

- I used convenience sampling, and 82% of respondents were aged 18 to 24.
- 77 people is enough to explore an idea, not to size a market.
- Purchase intention differed by age group (p = 0.039), but two of the groups had one or two people, so I would not rely on it.
- People rated a description, not a working product.

## Files

| File | What it is |
|---|---|
| `runwave_analysis.ipynb` | The full analysis with its charts and results |
| `paper/` | The research paper |
| `images/` | Charts used on this page |

The survey was anonymous, so the individual responses are not published. To run the notebook, install `requirements.txt` and put a survey export named `runwave_survey.xlsx` beside it.
