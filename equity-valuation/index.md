---
layout: default
title: Equity Valuation | José Sá Nunes
---

<p class="back-link"><a href="/#projects">&larr; Back to projects</a></p>

<h1 class="page-title">What are these seven companies worth?</h1>

<p class="page-lead">
A bank, a mine and a software company cannot be valued in the same way. I built one Excel model for each of seven listed companies, with the method that fits the business. My base case is below the share price in all seven. Only ASML and JPMorgan trade inside my bear to bull range.
</p>

<div class="project-links page-links">
  <a href="https://github.com/josepaulonunes/equity-valuation" target="_blank" rel="noopener">Models on GitHub</a>
</div>

<h2>Values</h2>

<div class="table-box">
<table class="data-table">
  <thead>
    <tr><th>Company</th><th>Price</th><th>Bear</th><th>Base</th><th>Bull</th></tr>
  </thead>
  <tbody>
    <tr><td>ASML</td><td>€1,254</td><td>588</td><td><strong>1,049</strong></td><td>1,423</td></tr>
    <tr><td>Microsoft</td><td>$459</td><td>196</td><td><strong>328</strong></td><td>448</td></tr>
    <tr><td>JPMorgan</td><td>$308</td><td>194</td><td><strong>281</strong></td><td>333</td></tr>
    <tr><td>Eli Lilly</td><td>$1,322</td><td>341</td><td><strong>769</strong></td><td>1,314</td></tr>
    <tr><td>GE Vernova</td><td>$799</td><td>199</td><td><strong>442</strong></td><td>775</td></tr>
    <tr><td>Safran</td><td>€324</td><td>109</td><td><strong>170</strong></td><td>215</td></tr>
    <tr><td>Cameco</td><td>$67</td><td>18</td><td><strong>33</strong></td><td>48</td></tr>
  </tbody>
</table>
</div>

<p>Values per share, with prices at 22 December 2026. Safran depends a lot on the dollar: with today's exchange rate for ever, instead of forward rates, the base case is 252.</p>

<img class="figure" loading="lazy" src="/equity-valuation/values.png" alt="Bear to bull value of the seven companies as a percentage of the share price, with the base case marked">

<h2>Methods</h2>

<ul class="findings">
  <li><strong>ASML:</strong> DCF with sales built from the number of machines and their price.</li>
  <li><strong>Microsoft:</strong> DCF by segment, with the spending on data centres modelled apart from the margins.</li>
  <li><strong>JPMorgan:</strong> tangible book value plus the profit above the cost of equity, because a DCF does not work for a bank.</li>
  <li><strong>Eli Lilly:</strong> DCF by medicine, with patients, price, probability of approval and patent expiry.</li>
  <li><strong>GE Vernova:</strong> DCF from orders and backlog, with an end to the gas turbine cycle.</li>
  <li><strong>Safran:</strong> DCF from the age of the engine fleet, because the profit comes from the service.</li>
  <li><strong>Cameco:</strong> each mine until its reserves end, plus a separate DCF for Westinghouse.</li>
</ul>

<h2>Data</h2>

<p>Accounts come from company filings and the source is next to each input. Forecasts are my own. The models and a one-page summary of each company are on <a href="https://github.com/josepaulonunes/equity-valuation" target="_blank" rel="noopener">GitHub</a>.</p>

<p class="disclaimer">Personal project using public data. Views are my own. Not investment advice.</p>
