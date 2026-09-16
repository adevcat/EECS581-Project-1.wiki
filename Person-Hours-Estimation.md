<p><em>We estimated effort using the <strong>Use Case Points (UCP)</strong> method from lecture, then sanity-checked the result with a quick bottom-up task estimate.</em></p>

<hr>

<h2>1. Actors (UAW)</h2>
<p>Minesweeper has one actor — the <strong>Player</strong>, interacting through the Qt GUI (a <em>Complex</em> actor = 3). Random mine placement and the OS are internal, not actors.</p>
<blockquote><strong>UAW = 3</strong></blockquote>

<hr>

<h2>2. Use Cases (UUCW)</h2>
<p>Weights: Simple (≤3 steps) = 5 · Average (4–7) = 10 · Complex (&gt;7) = 15.</p>
<table>
<thead>
<tr><th align="left">Use case</th><th align="left">Complexity</th><th align="right">Weight</th></tr>
</thead>
<tbody>
<tr><td>Start / configure a new game</td><td>Average</td><td align="right">10</td></tr>
<tr><td>Uncover a cell (incl. recursive flood-fill)</td><td>Complex</td><td align="right">15</td></tr>
<tr><td>Flag / unflag a cell</td><td>Simple</td><td align="right">5</td></tr>
<tr><td>Evaluate game outcome (win/loss)</td><td>Average</td><td align="right">10</td></tr>
<tr><td>View board &amp; status</td><td>Simple</td><td align="right">5</td></tr>
<tr><td align="left"><strong>UUCW total</strong></td><td></td><td align="right"><strong>45</strong></td></tr>
</tbody>
</table>

<hr>

<h2>3. Unadjusted Use Case Points</h2>
<blockquote><strong>UUCP = UUCW + UAW = 45 + 3 = 48</strong></blockquote>

<hr>

<h2>4. Complexity Factors</h2>
<ul>
<li><strong>TCF = 0.835</strong> — from the 13 technical factors (mostly low: not distributed, no concurrency or security; some weight for complex processing and extensibility).</li>
<li><strong>ECF = 0.92</strong> — from the 8 environmental factors (stable requirements, but a part-time student team).</li>
</ul>
<blockquote><strong>Adjusted UCP = 48 × 0.835 × 0.92 ≈ 36.9</strong></blockquote>

<hr>

<h2>5. Effort</h2>
<p>At the textbook rate of 20 hrs/UCP, UCP predicts <strong>~738 hours</strong> — unrealistic for a small game, since that rate is calibrated for large commercial systems. A bottom-up estimate across our components (Board Manager, Game Logic, Input Handler, UI, testing, docs, meetings) totals about <strong>130 person-hours</strong>, so that is our adopted estimate (an effective ~3.5 hrs/UCP).</p>
<table>
<thead>
<tr><th align="left">Metric</th><th align="left">Value</th></tr>
</thead>
<tbody>
<tr><td>Adopted effort</td><td>≈ <strong>130 person-hours</strong> total</td></tr>
<tr><td>Duration</td><td>≈ 7–8 hrs/week per person over the remaining ~2.5 weeks</td></tr>
<tr><td>Illustrative cost</td><td>≈ $3,900 at a notional $30/hr <em>(coursework is unpaid; shown to complete the method)</em></td></tr>
</tbody>
</table>

<hr>

<h2>Assumptions</h2>
<ul>
<li>Fixed 10×10 grid; mine count 10–20; single GUI player; no networking, accounts, or timer.</li>
<li>UCP over-predicts small projects, so the adopted number comes from the bottom-up estimate with UCP as a cross-check.</li>
<li>Actual hours are logged day-by-day per member (excluding lectures) and compared against this estimate at the end.</li>
</ul>

<hr>

<h2>Calculation at a Glance</h2>
<table>
<thead>
<tr><th align="left">Step</th><th align="right">Result</th></tr>
</thead>
<tbody>
<tr><td>Unadjusted Actor Weight (UAW)</td><td align="right">3</td></tr>
<tr><td>Unadjusted Use Case Weight (UUCW)</td><td align="right">45</td></tr>
<tr><td>Unadjusted UCP (UUCW + UAW)</td><td align="right">48</td></tr>
<tr><td>Technical Complexity Factor (TCF)</td><td align="right">0.835</td></tr>
<tr><td>Environmental Complexity Factor (ECF)</td><td align="right">0.92</td></tr>
<tr><td>Adjusted UCP</td><td align="right">≈ 36.9</td></tr>
<tr><td><strong>Adopted effort</strong></td><td align="right"><strong>≈ 130 hrs</strong></td></tr>
</tbody>
</table>