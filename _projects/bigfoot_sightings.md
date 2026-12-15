---
name: Bigfoot Sighting Reports Analysis
tools: [Python, Altair, vega-lite]
image: assets/pngs/cars.png
description: Exploring yearly trends and top states for BFRO Bigfoot sighting reports.
custom_js:
  - vega.min
  - vega-lite.min
  - vega-embed.min
  - justcharts
---

# Bigfoot Sighting Reports in the United States

<vegachart schema-url="{{ site.baseurl }}/assets/json/bfro_plot1.json" style="width: 100%"></vegachart>

The first plot shows the yearly count of Bigfoot sighting reports from 1970 to 2022 across different report classifications. I mapped the year to the x-axis as an ordinal variable (`O`), the report count to the y-axis as a quantitative variable (`Q`), and the classification (`Class A`, `Class B`, or `Class C`) to color as a nominal variable (`N`) using the `set2` scheme so each category is easy to distinguish. In Python, I converted the raw date strings into datetime format to extract the year, dropped rows with missing dates or states, filtered the timeline to 1970–2022, and grouped the records by year and classification.

For interactivity, I added a dropdown filter (`alt.selection_point` with `alt.binding_select`) that lets viewers switch between `Class A`, `Class B`, and `Class C` reports. Since the three categories have very different report volumes, viewing one class at a time avoids overlapping lines and makes yearly changes much clearer.

<vegachart schema-url="{{ site.baseurl }}/assets/json/bfro_plot2.json" style="width: 100%"></vegachart>

The second plot displays the top 15 U.S. states with the highest total number of sighting reports. This horizontal bar chart uses a quantitative encoding (`Q`) on the x-axis for total reports and a nominal encoding (`N`) on the y-axis for state names, sorted from highest to lowest. I also colored the bars by report count using the sequential `blues` color scheme to highlight the difference between leading states and the rest of the top 15. In Python, I aggregated the cleaned dataset using `value_counts()` on the state column and kept the top 15 states.

<div class="left">
{% include elements/button.html link="https://raw.githubusercontent.com/UIUC-iSchool-DataViz/is445_data/main/bfro_reports_fall2022.csv" text="The Data" %}
</div>

<div class="right">
{% include elements/button.html link="https://github.com/xuanhehe99/xuanhehe99.github.io/blob/main/python_notebooks/hw5_viz.ipynb" text="The Analysis" %}
</div>