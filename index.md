---
layout: default
title: José Sá Nunes
---

<div class="profile-header">

  <img class="profile-picture" src="/images/profile.jpg" alt="José Sá Nunes">
  
  <div class="profile-text">

    <h1>José Sá Nunes</h1>

    <div class="subtitle">
      <p>BSc in Economics, Nova School of Business and Economics</p>
      <p>Lisbon, Portugal</p>
    </div>

    <div class="social-links">
      <a href="mailto:jose.sanunes@outlook.com" class="email-link" title="jose.sanunes@outlook.com"><i class="fa-solid fa-envelope"></i><span>Email</span></a>
      <a href="https://linkedin.com/in/josepnunes/"><i class="fa-brands fa-linkedin"></i><span>LinkedIn</span></a>
      <a href="https://github.com/josepaulonunes"><i class="fa-brands fa-github"></i><span>GitHub</span></a>
    </div>

  </div>

</div>

<p class="blurb">
I am an Economics graduate from Nova SBE. My main interests are in Macroeconomics and Finance. Here you will find my projects and research.
</p>

<h2 id="projects">Projects</h2>

<div class="projects">

  <div class="project-card">
    <a href="/equity-valuation/" class="project-thumb"><img src="/equity-valuation/card.png" alt="Bear to bull value of seven companies as a percentage of the share price"></a>
    <div class="project-body">
      <h3><a href="/equity-valuation/">Equity Valuation</a></h3>
      <p>Excel models of seven listed companies, each with the method that fits the business. My base case is below the share price in all of them, by 8% in JPMorgan and by half in Cameco.</p>
      <p class="tools">Excel</p>
      <div class="project-links">
        <a href="/equity-valuation/">Project page</a>
        <a href="https://github.com/josepaulonunes/equity-valuation" target="_blank" rel="noopener">Models</a>
      </div>
    </div>
  </div>

  <div class="project-card">
    <a href="/electricity-tracker/" class="project-thumb"><img src="/electricity-tracker/card.png" alt="Hourly prices in 26 European markets on one day, with negative prices in blue"></a>
    <div class="project-body">
    <h3><a href="/electricity-tracker/">Electricity Prices in Europe</a></h3>
      <p>Hourly prices in 26 European markets since 2019, updated every day. In 2026 Spain had 725 hours with a price below zero, and solar earns a little more than half the average price in most countries.</p>
      <p class="tools">Python, SQL, Streamlit, GitHub Actions</p>
      <div class="project-links">
        <a href="/electricity-tracker/">Project page</a>
        <a href="https://european-electricity-tracker.streamlit.app/" target="_blank" rel="noopener">Live app</a>
        <a href="https://github.com/josepaulonunes/european-electricity-tracker" target="_blank" rel="noopener">Code</a>
      </div>
    </div>
  </div>

  <div class="project-card">
    <a href="/fuel-prices/" class="project-thumb"><img src="/fuel-prices/card.png" alt="Price of a litre of diesel split into crude oil, refining and margins, and taxes"></a>
    <div class="project-body">
      <h3><a href="/fuel-prices/">Fuel Prices in Portugal</a></h3>
      <p>Are petrol stations quick to raise prices and slow to cut them? For diesel, cuts arrive about a week late, and three weeks late when prices jumped in 2022 and 2026. In the end almost all of it arrives.</p>
      <p class="tools">Python, Tableau</p>
      <div class="project-links">
        <a href="/fuel-prices/">Project page</a>
        <a href="https://public.tableau.com/app/profile/josepnunes/viz/FuelpricesinPortugalvsBrent/Fuelpricesdashboard" target="_blank" rel="noopener">Dashboard</a>
        <a href="https://github.com/josepaulonunes/fuel-prices-portugal" target="_blank" rel="noopener">Code</a>
      </div>
    </div>
  </div>

</div>

<h2 id="academic">Academic Research</h2>

<p class="section-note">Written during my bachelor's degree.</p>

<ul class="papers">

<li>
<a href="/PISA_ICT_Math.pdf"><strong>The Impact of ICT Regulations on the Achievement Gap in Mathematics: A Cross-Sectional Analysis</strong></a>
<span class="clickable-paper">[Summary]</span>
<div class="abstract">
<p>Does stricter school-level regulation of phones and digital devices narrow the maths gap between disadvantaged students and their better-off peers? Using PISA 2022 data on about 82,000 students in ten economies, we estimate weighted least squares models that add socioeconomic, behavioural, school and country fixed-effect controls step by step. Once country fixed effects are included, moving from the least to the most regulated schools is associated with about 25 more points in maths (more than a year of schooling), and about 35 points for disadvantaged students. These are associations from cross-sectional data, not causal effects.</p>
<p><strong>My contribution:</strong> Wrote the results section and coded all figures and tables. <strong>Grade:</strong> 19/20</p>
</div>
</li>

<li>
<a href="/EU_Innovation_Gaps.pdf"><strong>Socioeconomic and Structural Factors in Innovation Gaps: Eastern vs. Western European Union</strong></a>
<span class="clickable-paper">[Summary]</span>
<div class="abstract">
<p>Why do Eastern EU member states file far fewer patents than Western ones? Using 2017 data for 27 EU countries (patent applications to the European Patent Office, R&amp;D spending, tertiary education, population and unemployment), we estimate OLS models with an East-West indicator and check robustness with HC3 robust standard errors, VIF and RESET tests. Even after these controls, Eastern countries file roughly 45% fewer patents: the factors we measure do not close the gap, which points to institutional differences our data cannot capture.</p>
<p><strong>My contribution:</strong> Wrote the results section, ran the robustness checks, and coded all figures and tables in R. <strong>Grade:</strong> 18/20</p>
</div>
</li>

<li>
<a href="/Tuition_Fee_Reform.pdf"><strong>Tuition Fee Reform: Policy Recommendation</strong></a>
<span class="clickable-paper">[Summary]</span>
<div class="abstract">
<p>Should university students pay higher tuition fees? Drawing on evidence from Germany's 2007 tuition fee reforms and on public economics tools (externalities, tax incidence, the Ramsey rule and welfare criteria), I argue that raising fees reduces enrolment, falls hardest on low-income students, and is both inefficient and inequitable.</p>
<p><strong>Grade:</strong> 18/20</p>
</div>
</li>

</ul>

<script>
document.addEventListener("DOMContentLoaded", function () {

  // Copy email on click
  document.querySelectorAll(".email-link").forEach(function (el) {
    el.addEventListener("click", function () {
      var addr = "jose.sanunes@outlook.com";
      if (navigator.clipboard) { navigator.clipboard.writeText(addr).catch(function () {}); }
      var label = el.querySelector("span");
      label.textContent = "Copied: " + addr;
      setTimeout(function () { label.textContent = "Email"; }, 2500);
    });
  });

  // Show or hide summaries
  document.querySelectorAll(".clickable-paper").forEach(function (el) {
    el.style.cursor = "pointer";
    el.addEventListener("click", function () {
      const next = el.closest("li").querySelector(".abstract");
      if (next) {
        next.style.display = (next.style.display === "block") ? "none" : "block";
        el.classList.toggle("open");
      }
    });
  });

});
</script>
