---
layout: default
title: Fuel Prices in Portugal | José Sá Nunes
---

<p class="back-link"><a href="/#projects">&larr; Back to projects</a></p>

<h1 class="page-title">Do fuel prices fall as fast as they rise?</h1>

<p class="page-lead">
People say petrol stations are quick to raise prices and slow to cut them. I tested it with weekly data from 2019 to 2026. For diesel it is partly true: cuts arrive later, mostly when prices are jumping around, but in the end almost all of it arrives.
</p>

<div class="project-links page-links">
  <a href="https://public.tableau.com/app/profile/josepnunes/viz/FuelpricesinPortugalvsBrent/Fuelpricesdashboard" target="_blank" rel="noopener">Tableau dashboard</a>
  <a href="https://github.com/josepaulonunes/fuel-prices-portugal" target="_blank" rel="noopener">Code and data</a>
</div>

<h2>Rises and cuts</h2>

<p>In most years, cuts in diesel are about a week late. In 2022 and 2026, when prices jumped, it took about three weeks. If diesel gets 5 cents cheaper in a year like that, the delay costs up to 60 cents on a 50 litre tank. For gasoline I found no clear difference.</p>

<img class="figure" loading="lazy" src="/fuel-prices/rises_and_cuts.png" alt="Change in the diesel pump price in the weeks after a 1 cent change in cost, in 2022 and 2026 and in the other years">

<h2>What is in a litre of diesel</h2>

<p>At the end of September a litre cost 2.19 euros, and 39% of it was tax. The petrol station part has stayed around 14 cents since 2019. The part that grew the most is refining, biofuel and transport, from 12 cents in 2019 to 41 in 2026.</p>

<img class="figure" loading="lazy" src="/fuel-prices/litre_of_diesel.png" alt="Price of a litre of diesel split into crude oil, refining, petrol station and taxes, 2019 to 2026">

<h2>Why it is cheaper in Spain</h2>

<p>Tax. In 2026 diesel cost 23 cents more in Portugal, but before taxes it was 6 cents cheaper. The small gap in 2022 is misleading, because Spain's 20 cent discount is not in the data.</p>

<img class="figure" loading="lazy" src="/fuel-prices/portugal_spain.png" alt="Difference in the price of diesel between Portugal and Spain by year, at the pump and before taxes">

<h2>Next Monday's price</h2>

<p>Pump prices change on Mondays. With what is known on Friday, my model misses the change in diesel by 0.85 cents on average, against 3 cents if you assume the price stays the same. I tested it on 91 weeks of 2025 and 2026 that it had not seen.</p>

<h2>Data</h2>

<p>Pump prices from the European Commission's Weekly Oil Bulletin, reference prices from ENSE, and crude oil and exchange rates from FRED, up to September 2026. The cost is the ENSE reference price, a benchmark and not what each company really pays. The model and the checks are on <a href="https://github.com/josepaulonunes/fuel-prices-portugal" target="_blank" rel="noopener">GitHub</a>.</p>

<p class="disclaimer">Personal project using public data. Views are my own.</p>
