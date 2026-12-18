# Beyond the Podium | Summer Olympics, 1896–2024

**[Open the interactive dashboard](https://rrui-chn.github.io/olympic-games-analytics/)** · [Explore results by sport and delegation](https://rrui-chn.github.io/olympic-games-analytics/details.html)

How has women's participation changed over time? Which sports account for a delegation's medal results? This two-page dashboard explores 252,565 athlete–event records from the Summer Olympics.

![Details dashboard showing participation, medal records and sport comparisons for Paris 2024](preview.png)

## Explore the dashboard

Download the project, extract the files and open `index.html` in a desktop browser. Both pages work offline.

In **Details**, women account for **49.1%** of the 14,892 event entries in Paris 2024. Filter by sport to see how that share varies. The historical chart stays visible for context.

Try **2024 → ESP → Football**. Spain's men's football gold accounts for 22 of its 83 medal records because the dataset counts each team member separately. The official medal table counts the team win once.

## My contribution

I designed the dashboard layout and navigation across both pages. My teammates created the four Overview charts and proposed the presentation outline. I built the slide deck around that outline.

We used Python, pandas and Altair for the Overview charts, and JavaScript and SVG for the interactive Details page.

**Data source** · [Summer Olympics Medals, 1896–2024 on Kaggle](https://www.kaggle.com/datasets/stefanydeoliveira/summer-olympics-medals-1896-2024)
