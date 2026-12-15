# GeoAid: which countries need aid most?

**Groups 167 countries by health and economic conditions to show where aid money is needed most.**

**[Try the live app](https://ngo-country-data.streamlit.app/)**. If it is asleep, click the wake-up button and allow a few minutes.

![World map of countries coloured by group: underdeveloped, developing and developed](assets/world-map.png)

<sub>Grey areas are not in the dataset.</sub>

## The problem

HELP International, an NGO, has $10 million to give and needs a fair, data-based way to choose where it goes. There are no ready-made labels, so the groups have to come from the data.

## Result

The model finds three distinct profiles. **48 countries fall in the highest-need group**, where child mortality is about 18 times higher than in the developed group.

| Average per country | Underdeveloped | Developing | Developed |
|---|---|---|---|
| Countries | 48 | 82 | 37 |
| Child deaths per 1,000 births | 92 | 22 | 5 |
| Income per person | $3,938 | $12,281 | $42,691 |
| Inflation | 10.4% | 7.5% | 2.6% |

**How reliable are the groups?** The silhouette score is 0.30, which means they overlap at the edges. Use them as a shortlist to look into further, not a final ranking.

## Approach

1. Put nine indicators, such as income, life expectancy and child mortality, on the same scale
2. Used PCA to reduce them to five components that keep 95% of the information
3. Chose three groups by comparing elbow and silhouette plots for 2 to 10 groups
4. Grouped the countries with K-Means and named each group from its averages
5. Deployed a Streamlit app that classifies a country from its figures

![Box plots comparing the three groups on each indicator](assets/cluster-profiles.png)

**Built with** Python, pandas, scikit-learn, Yellowbrick, Plotly and Streamlit. The full analysis is in [the notebook](HELP%20NGO%20Clustering.ipynb).

## Run it locally

```bash
git clone https://github.com/rahulbohra57/GeoAid-Data-Driven-Aid-Allocation-Engine.git
cd GeoAid-Data-Driven-Aid-Allocation-Engine
pip install -r requirements.txt
streamlit run app.py
```
