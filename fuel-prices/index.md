---
layout: default
title: Fuel Prices in Portugal | José Sá Nunes
---

<p class="back-link"><a href="/#projects">&larr; Back to projects</a></p>

<h1 class="page-title">Fuel Prices in Portugal</h1>

<p class="page-lead">
People say petrol stations are quick to raise prices and slow to cut them. I tested it with weekly data from 2019 to 2026. Cuts take a week or two longer to arrive, but in the end stations pass on about the same.
</p>

<div class="project-links page-links">
  <a href="https://public.tableau.com/app/profile/jos.nunes7914/viz/FuelpricesinPortugalvsBrent/Fuelpricesdashboard" target="_blank" rel="noopener">Tableau dashboard</a>
  <a href="https://github.com/josepaulonunes/fuel-prices-portugal" target="_blank" rel="noopener">Code and data</a>
</div>

<h2>Rises and cuts</h2>

<p>When the cost of diesel goes up by 1 cent, the pump price ends up 0.90 cents higher. When it goes down by 1 cent, it ends up 0.85 cents lower. That difference is not statistically significant (p = 0.37). For gasoline it is 0.78 both ways.</p>

<img class="figure" loading="lazy" src="/fuel-prices/pass_through.png" alt="Change in the diesel pump price in the weeks after a 1 cent change in cost">

<p>Against crude oil, diesel does rise more than it falls, but that comes from 2022, when refined diesel became scarce. Without that year the difference is no longer significant.</p>

<h2>Half the price is tax</h2>

<p>Taxes are 49% of the price of diesel. They are also why it costs 12 cents per litre more than in Spain. Before taxes, Portugal is 2 cents cheaper.</p>

<img class="figure" loading="lazy" src="/fuel-prices/diesel_litre.png" alt="Price of a litre of diesel split into crude oil, refining and margins, and taxes, 2019 to 2026">

<h2>Next Monday's price</h2>

<p>Pump prices change on Mondays, based on the week before. My model predicts the change in diesel with an average error of 1.1 cents, against 3 cents if you assume the price stays the same. I tested it on 91 weeks of 2025 and 2026 that it had not seen.</p>

<h2>Data</h2>

<p>Pump prices from the European Commission's Weekly Oil Bulletin, reference costs from ENSE, and crude oil and exchange rates from FRED, up to September 2026. The cost in the first chart is the ENSE reference price, a benchmark and not what each company really pays. The regressions and robustness checks are on <a href="https://github.com/josepaulonunes/fuel-prices-portugal" target="_blank" rel="noopener">GitHub</a>.</p>

<p class="disclaimer">Personal project using public data. Views are my own.</p>
