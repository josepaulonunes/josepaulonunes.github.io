---
layout: default
title: Electricity Prices in Europe | José Sá Nunes
---

<style>
.price-table {border-collapse: separate; border-spacing: 1px; width: 100%; table-layout: fixed; font-size: 0.8em; line-height: 1.2;}
.price-table th {width: 128px; font-weight: normal; text-align: left; white-space: nowrap; padding-right: 8px; color: #555;}
.price-table td {height: 19px; padding: 0;}
.price-table .average {width: 28px; text-align: right; font-weight: bold; padding-right: 8px; color: #333;}
.price-key span {display: inline-block; margin-right: 1em; white-space: nowrap;}
.price-key i {display: inline-block; width: 12px; height: 12px; margin-right: 5px; border: 1px solid #ddd; vertical-align: -1px;}
</style>

<p class="back-link"><a href="/#projects">&larr; Back to projects</a></p>

<h1 class="page-title">Electricity Prices in Europe</h1>

<p class="page-lead">
Electricity has a different price every hour, and sometimes it goes below zero. I follow 26 European markets, with data since 2019.
</p>

<div class="project-links page-links">
  <a href="https://european-electricity-tracker.streamlit.app/" target="_blank" rel="noopener">Open the app</a>
  <a href="https://github.com/josepaulonunes/european-electricity-tracker" target="_blank" rel="noopener">Code and data</a>
</div>

<h2 id="price-title">Latest prices, hour by hour</h2>

<table class="price-table" id="price-table"></table>
<p class="viz-note price-key" id="price-key"></p>
<p class="viz-note" id="price-note">Loading the latest prices.</p>

<script>
// Read the latest prices from the project on GitHub and draw one coloured square for each hour
const file = "https://raw.githubusercontent.com/josepaulonunes/european-electricity-tracker/main/data/latest_day.csv";
const colours = ["#3f7cc4", "#fdf4d3", "#fbdd8f", "#f6b354", "#e67f3c", "#c94d2c", "#972820", "#5a1014"];
const steps = ["Below 0", "0 to 50", "50 to 100", "100 to 150", "150 to 200", "200 to 250", "250 to 300", "Over 300"];

function drawPrices(text) {
  const table = document.getElementById("price-table");
  const lines = text.trim().split("\n").slice(1);
  let day = "";

  // First row: the hours, written every 6 columns
  const header = table.insertRow();
  header.appendChild(document.createElement("th"));
  header.insertCell().className = "average";
  for (let hour = 0; hour < 24; hour += 6) {
    const cell = header.insertCell();
    cell.colSpan = 6;
    cell.textContent = hour + ":00";
  }

  // One row for each country: name, average and 24 colours
  for (const line of lines) {
    const values = line.split(",");
    const prices = values.slice(2).filter(value => value !== "").map(Number);
    if (prices.length === 0) { continue; }
    day = values[1];

    const row = table.insertRow();
    const name = document.createElement("th");
    name.textContent = values[0];
    row.appendChild(name);
    const average = row.insertCell();
    average.className = "average";
    average.textContent = Math.round(prices.reduce((a, b) => a + b) / prices.length);

    for (const value of values.slice(2)) {
      const cell = row.insertCell();
      if (value === "") { continue; }
      const step = Math.min(7, Math.max(0, Math.floor(value / 50) + 1));
      cell.style.background = colours[step];
      cell.title = value + " €/MWh";
    }
  }

  // Colour key and date
  const key = document.getElementById("price-key");
  for (let i = 0; i < 8; i++) {
    const item = document.createElement("span");
    const square = document.createElement("i");
    square.style.background = colours[i];
    item.append(square, steps[i]);
    key.appendChild(item);
  }
  const date = new Date(day + "T12:00").toLocaleDateString("en-GB", {day: "numeric", month: "long", year: "numeric"});
  document.getElementById("price-title").textContent = "Prices on " + date;
  document.getElementById("price-note").textContent = "€ per MWh, Central European time. The number is the average of the day. Updated every afternoon.";
}

fetch(file)
  .then(response => { if (!response.ok) { throw new Error(); } return response.text(); })
  .then(drawPrices)
  .catch(() => { document.getElementById("price-note").textContent = "The latest prices could not be loaded. You can still see them in the app."; });
</script>

<h2>More hours below zero in the south</h2>

<p>A price below zero means producers pay to sell their power. From 2025 to 2026 it went from 555 to 725 hours in Spain, from 200 to 581 in Portugal and from 115 to 522 in Greece. In 2023 none of the three had any.</p>

<p>Most are only just below zero. Counting only the ones below -1 €/MWh, Portugal and Greece still go up, but Spain goes down. The Nordic and Baltic markets had far fewer than in 2025, but one year is not a trend.</p>

<img class="figure" loading="lazy" src="/electricity-tracker/negative_hours.png" alt="Hours with a negative price in each country in 2025 and 2026">

<h2>Solar earns a little more than half the average price</h2>

<p>Solar panels all produce at the same hours, so they push down the price they sell at. In 2019 they earned between 92% and 102% of the average price. In 2026 it is 50% to 63% in most countries. Northern Italy (81%) and Finland (72%) are higher.</p>

<img class="figure" loading="lazy" src="/electricity-tracker/solar_capture.png" alt="Price earned by solar as a share of the average price, 2019 to 2026">

<h2>Data</h2>

<p>Day-ahead prices and solar production from ENTSO-E. The 2026 numbers in the text go up to 21 December. Italy, Denmark, Sweden and Norway have several market zones and I show one of each. Since October 2025 the market uses 15-minute prices, which I average into hours, so the latest hours below zero are a bit undercounted. The rest is on <a href="https://github.com/josepaulonunes/european-electricity-tracker" target="_blank" rel="noopener">GitHub</a>.</p>

<p class="disclaimer">Personal project using public data. Views are my own.</p>
