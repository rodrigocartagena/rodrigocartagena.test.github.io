<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Rodrigo Cartagena</title>
  <style>
    * { box-sizing: border-box; }
    body {
      margin: 0;
      font-family: 'Segoe UI', sans-serif;
      background-color: white;
      color: black;
    }
    header {
      background-color: #0f172a;
      color: white;
      padding: 2rem;
      text-align: center;
    }
    nav {
      background-color: #1e293b;
      display: flex;
      justify-content: center;
      flex-wrap: wrap;
    }
    nav a {
      color: #f1f5f9;
      padding: 1rem 2rem;
      display: block;
      text-decoration: none;
    }
    nav a:hover { background-color: #334155; }
    .tab-content {
      display: none;
      padding: 2rem;
      max-width: 900px;
      margin: auto;
    }
    .active { display: block; }

    /* BLOG styles */
    .blog-list {
      list-style: none;
      padding: 0;
      margin: 1rem 0 2rem 0;
      display: grid;
      gap: 1rem;
    }
    .blog-card {
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 1rem 1.25rem;
      background: #f8fafc;
      transition: transform .12s ease, box-shadow .12s ease;
      cursor: pointer;
    }
    .blog-card:hover {
      transform: translateY(-2px);
      box-shadow: 0 6px 18px rgba(15, 23, 42, 0.12);
      background: #eef2ff;
    }
    .blog-card h4 { margin: 0 0 .25rem 0; color: #0f172a; }
    .blog-card p { margin: 0; color: #334155; font-size: .95rem; }
    .blog-article { display: none; }
    .blog-article.active { display: block; }
    .blog-toolbar {
      display: flex;
      align-items: center;
      gap: .75rem;
      margin-bottom: 1rem;
    }
    .btn {
      border: 1px solid #1e293b;
      background: #0f172a;
      color: #fff;
      padding: .5rem .9rem;
      border-radius: 10px;
      cursor: pointer;
    }
    .btn:hover { background: #1e293b; }
    .hint { font-size: .9rem; color: #475569; }
    .info-panel {
      max-width: 900px;
      margin: 12px 0 0 0;
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 1rem;
      display:none;
    }
    .chart-wrap {
      margin: 20px auto;
      background: #f8fafc;
      border: 1px solid #e2e8f0;
      border-radius: 12px;
      padding: 1rem;
    }
  </style>
</head>
<body>
  <header>
    <h1 style="font-size: 3rem;">Rodrigo Cartagena</h1>
    <p style="font-size: 1.2rem;">Aspiring Engineer | Aviation Enthusiast | Science & Math Explorer</p>
  </header>

  <nav>
    <a href="#" onclick="showTab('home')">Home</a>
    <a href="#" onclick="showTab('cv')">CV</a>
    <a href="#" onclick="showTab('blogs')">Blogs</a>
  </nav>

  <!-- HOME -->
  <div id="home" class="tab-content active">
    <h2>Welcome</h2>
    <p>Hello! I'm Rodrigo Cartagena,</p>
    <p>I grew up in Bolivia, a country with huge mountains, dense jungles, and wide, open spaces that can feel like a different world. Since getting from one place to another wasn't always easy or cheap, airplanes were like magic. They could fly over the Andes, cut through the Amazon, and connect people in just a few hours. That wonder from childhood soon became a genuine passion.</p>
    <p>Because of my passion for flying, I immediately became interested in STEM fields, particularly math, physics, and astronomy. I even had the privilege of competing internationally on behalf of Bolivia! The most important thing I've learned from every obstacle is that you can't merely admire airplanes; you must know about them, find ways to improve them, and ensure that flying is affordable and accessible for everyone.</p>
    <p>But science isn't everything! I also love music—learning to play the violin and piano has taught me that often the greatest way to grasp the world is via a melody—astronomy, which reminds me how small and magnificent we are in the universe, and chess, which taught me to think a few steps ahead constantly.</p>
    <p>I enjoy seeing amazing places, learning about different cultures, and traveling. Every journey motivates me to set higher goals and put in more effort to create a future where flying is accessible, easier, and cleaner.</p>
    <p>I appreciate you joining me on this journey to build a world where technology preserves the environment, fosters human connection, and makes advancement accessible to everyone!</p>
    <p>Additionally, never forget that the sky is only the beginning!</p>
  </div>

  <!-- CV -->
  <div id="cv" class="tab-content">
    <h1>My CV</h1>
    <h3>My contact information:</h3>
    <ul>
      <li>Email: rodrigocartagenav10@gmail.com </li>
      <li>Let's connect on <a href="https://www.linkedin.com/in/rodrigo-cartagena-81494a1b5/" target="_blank" rel="noopener">LinkedIn</a></li>
    </ul>
    <hr/>
    <h3>Education</h3>
    <ul>
      <li>Jordan High School, Katy TX, USA – Student 10th Grade</li>
      <li>Seven Lakes Junior High, Katy TX, USA</li>
      <li>Alemán-Deutsche Schule Santa Cruz, Bolivia</li>
    </ul>
    <hr/>
    <h3>Languages</h3>
    <ul>
      <li>English (Advanced) | Spanish (Native) | Guaraní-Indigenous (Basic) | German (Intermediate) | Portuguese (Basic)</li>
    </ul>
    <hr>
    <h3>Hobbies and Interests</h3>
    <ul>
      <li>Violin | Piano | Astronomy Club | Swimming | Tennis | Basketball</li>
    </ul>
    <hr>
  </div>

  <!-- BLOGS -->
  <div id="blogs" class="tab-content">
    <h2>Blogs</h2>

    <ul id="blogList" class="blog-list">
      <li class="blog-card" onclick="openBlogArticle('skyward')">
        <h4>Skyward Emissions: How Aviation Fuel Use Has Changed — and What It Means for Climate Change</h4>
        <p>Data, context, and what to watch in decarbonizing flight.</p>
      </li>
    </ul>

    <!-- Article: Skyward Emissions -->
    <div id="blog-skyward" class="blog-article">
      <div class="blog-toolbar">
        <button class="btn" onclick="returnToBlogList()">← Back to Blogs</button>
        <span class="hint">Long read · with interactive chart</span>
      </div>

      <h3>Skyward Emissions: How Aviation Fuel Use Has Changed — and What It Means for Climate Change</h3>

      <p><em>Aviation is a small share of global energy use but punches above its weight in climate impact.</em> Over the last decades, new aircraft and operations have made flying far more fuel-efficient. Still, global jet fuel consumption and the climate footprint of the sector remain large — and the industry faces a steep challenge to decarbonize at the scale and speed climate science demands.</p>

      <h4>What the data show</h4>
      <p>Global jet fuel demand fell during the COVID shock but rebounded quickly as travel recovered. The <a href="https://www.iea.org/data-and-statistics/charts/global-aviation-fuel-consumption-2013-2021" target="_blank" rel="noopener">IEA’s historical charts</a> show year-by-year jet-fuel consumption trends (2013–2021) and are a good starting point for plotting recent recovery and pre-pandemic growth.</p>

      <p>Longer-term efficiency gains are real: analyses by the <a href="https://theicct.org/publication/aviation-global-jet-aircraft-fuel-burn-jan25/" target="_blank" rel="noopener">ICCT</a> find the average fuel burn of newly delivered jets decreased by roughly <strong>43%</strong> from 1970 to 2024, averaging about a 1% per-year reduction in block fuel intensity. Those gains come from better engines, lighter airframes, and improved operations — but improvements have slowed recently.</p>

      <p>Yet despite efficiency gains, sustainable fuels and zero-carbon propulsion are still tiny in the overall fuel mix. The <a href="https://www.iea.org/reports/aviation" target="_blank" rel="noopener">IEA</a> notes SAFs account for well under 1% of aviation fuel consumed today — meaning nearly all jet fuel burned is fossil kerosene.</p>

      <p>Finally, the policy and industrial picture is mixed: <a href="https://www.icao.int/environmental-protection/CORSIA/Pages/default.aspx" target="_blank" rel="noopener">ICAO’s CORSIA mechanism</a> and airline pledges aim for net-zero by 2050, but reporting and offset integrity remain contested; recent <a href="https://www.reuters.com/business/sustainable-business/exclusive-airlines-sustainable-fuel-plans-face-delays-cancellations-data-shows-2023-09-14/" target="_blank" rel="noopener">reporting</a> has shown many announced SAF projects have stalled or failed, limiting near-term supply growth.</p>

      <h4>Why aviation matters for climate</h4>
      <p><strong>Aviation emissions are unique:</strong> aircraft emit CO₂ at altitude, and contrails and other non-CO₂ effects (NOₓ, contrail cirrus) multiply their warming impact. Even if aviation stays a single-digit percentage of global CO₂ today, rapid post-pandemic traffic growth without meaningful fuel replacement would push cumulative warming higher — a problem climate models flag as significant for reaching Paris targets.</p>

      <div class="chart-wrap">
        <canvas id="fuelChart" style="max-width: 860px; margin: 0 auto; display: block;"></canvas>
        <div id="eventInfo" class="info-panel"></div>
      </div>

      <h4>Solutions & what big companies are doing</h4>

      <h5>Sustainable Aviation Fuels (SAF)</h5>
      <p><strong>SAF</strong> (HEFA, waste-to-jet, power-to-liquid) can cut lifecycle CO₂ vs fossil jet fuel, but supply is tiny and production is expensive. Airlines and oil/energy firms have launched SAF partnerships and offtake agreements (for example <a href="https://www.united.com/en/us/fly/about/sustainability" target="_blank" rel="noopener">United’s SAF program</a>), but many announced projects have been delayed or canceled, and <a href="https://www.reuters.com/business/sustainable-business/exclusive-airlines-sustainable-fuel-plans-face-delays-cancellations-data-shows-2023-09-14/" target="_blank" rel="noopener">independent reporting</a> shows only a small fraction of announced SAF plants are operational.</p>

      <h5>Hydrogen and fuel cells / combustion</h5>
      <p>Aircraft makers are exploring hydrogen long-term. <a href="https://www.airbus.com/en/innovation/zero-emission/hydrogen/zeroe" target="_blank" rel="noopener">Airbus</a> has public ZEROe hydrogen concept work and continues R&D into hydrogen fuel-cell and turbine concepts; startups like <a href="https://www.zeroavia.com/" target="_blank" rel="noopener">ZeroAvia</a> are developing hydrogen powertrains, though the commercial path to scale is uncertain.</p>

      <h4>Future work</h4>
      <ul>
        <li><a href="https://www.iea.org/reports/aviation" target="_blank" rel="noopener">SAF scale-up</a> &amp; feedstock availability tracking</li>
        <li><a href="https://theicct.org/publication/aviation-global-jet-aircraft-fuel-burn-jan25/" target="_blank" rel="noopener">Aircraft efficiency standards</a> (ICCT, ICAO)</li>
        <li>Hydrogen feasibility trials &amp; infrastructure buildout</li>
        <li>Policy &amp; mandates (EU SAF mandate, US incentives)</li>
      </ul>

      <h5>References</h5>
      <ul>
        <li><a href="https://www.iea.org/data-and-statistics/charts/global-aviation-fuel-consumption-2013-2021" target="_blank" rel="noopener">IEA Global Aviation Fuel Consumption</a></li>
        <li><a href="https://theicct.org/publication/aviation-global-jet-aircraft-fuel-burn-jan25/" target="_blank" rel="noopener">ICCT Aircraft Fuel Burn Trends</a></li>
        <li><a href="https://www.icao.int/environmental-protection/CORSIA/Pages/default.aspx" target="_blank" rel="noopener">ICAO CORSIA</a></li>
        <li><a href="https://www.reuters.com/business/sustainable-business/exclusive-airlines-sustainable-fuel-plans-face-delays-cancellations-data-shows-2023-09-14/" target="_blank" rel="noopener">Reuters SAF Project Delays</a></li>
        <li><a href="https://www.united.com/en/us/fly/about/sustainability" target="_blank" rel="noopener">United Airlines SAF Program</a></li>
        <li><a href="https://www.airbus.com/en/innovation/zero-emission/hydrogen/zeroe" target="_blank" rel="noopener">Airbus ZEROe Project</a></li>
        <li><a href="https://www.zeroavia.com/" target="_blank" rel="noopener">ZeroAvia Hydrogen Aircraft</a></li>
      </ul>
    </div>
  </div>

  <script>
    function showTab(tabId) {
      const tabs = document.querySelectorAll('.tab-content');
      tabs.forEach(tab => tab.classList.remove('active'));
      document.getElementById(tabId).classList.add('active');
      if (tabId === 'blogs') { returnToBlogList(); }
    }

    function openBlogArticle(which) {
      document.getElementById('blogList').style.display = 'none';
      document.querySelectorAll('.blog-article').forEach(el => el.classList.remove('active'));
      document.getElementById('blog-' + which).classList.add('active');

      // Ensure chart initializes AFTER the article becomes visible
      if (which === 'skyward') { setTimeout(initFuelChart, 50); }
    }

    function returnToBlogList() {
      document.getElementById('blogList').style.display = 'grid';
      document.querySelectorAll('.blog-article').forEach(el => el.classList.remove('active'));
      const info = document.getElementById('eventInfo');
      if (info) { info.style.display = 'none'; info.innerHTML = ''; }
    }
  </script>

  <!-- Chart.js -->
  <script src="https://cdn.jsdelivr.net/npm/chart.js@4.4.3"></script>
  <script>
    let skyChart;

    function initFuelChart() {
      const canvas = document.getElementById('fuelChart');
      if (!canvas) return;
      const ctx = canvas.getContext('2d');

      // Destroy prior instance if user navigates away and back
      if (skyChart) { skyChart.destroy(); skyChart = null; }

      // Example series (illustrative)
      const labels = [1970, 1980, 1990, 2001, 2008, 2013, 2019, 2020, 2024];
      const values = [150, 180, 200, 195, 185, 220, 245, 160, 240]; // Mt (example)

      const eventDetails = {
        1970: "First-gen wide-bodies expand capacity; higher fuel burn per passenger than today.",
        1980: "Twin-engine ETOPS and efficiency gains begin to spread.",
        1990: "Operational improvements & higher load factors reduce per-seat intensity.",
        2001: "9/11 demand shock; security changes; gradual recovery afterward.",
        2008: "Oil price spike + Great Financial Crisis depress traffic temporarily.",
        2013: "Recovery continues; LCC growth & hub-and-spoke efficiency raise total demand.",
        2019: "Pre-COVID peak traffic; efficiency improves but total fuel still high.",
        2020: "COVID shock collapses demand; historic one-year drop in fuel burn.",
        2024: "Rebound near/above prior highs; SAF still <1% of fuel; contrails/non-CO₂ remain concerns."
      };

      skyChart = new Chart(ctx, {
        type: 'line',
        data: {
          labels,
          datasets: [{
            label: 'Global Aviation Fuel Consumption (Mt)',
            data: values,
            fill: false,
            borderColor: '#2563eb',
            pointBackgroundColor: '#1e40af',
            tension: 0.2,
            pointRadius: 4,
            pointHoverRadius: 6
          }]
        },
        options: {
          responsive: true,
          maintainAspectRatio: true,
          plugins: {
            tooltip: {
              callbacks: {
                afterLabel: function(context) {
                  const year = context.label;
                  return eventDetails[year] ? "Event: " + eventDetails[year] : "";
                }
              }
            },
            legend: { display: true }
          },
          scales: {
            x: { ticks: { color: '#0f172a' }, grid: { color: '#e2e8f0' } },
            y: {
              beginAtZero: false,
              title: { display: true, text: 'Million tonnes (Mt)' },
              ticks: { color: '#0f172a' },
              grid: { color: '#e2e8f0' }
            }
          },
          onClick: (evt) => {
            const info = document.getElementById('eventInfo');
            const points = skyChart.getElementsAtEventForMode(evt, 'nearest', { intersect: true }, true);
            if (points.length) {
              const idx = points[0].index;
              const year = labels[idx];
              const value = values[idx];
              const detail = eventDetails[year] || 'No event data available.';
              info.innerHTML = `
                <strong>${year}</strong> — ~${value} Mt estimated fuel consumption.<br/>
                <em>Context:</em> ${detail}<br/>
                <span style="color:#334155">Higher total fuel burn contributes to CO₂ and non-CO₂ effects (e.g., contrails), amplifying climate impact.</span>
              `;
              info.style.display = 'block';
            }
          }
        }
      });
    }

    // Optional: resize chart on window resize
    window.addEventListener('resize', () => {
      if (skyChart) skyChart.resize();
    });
  </script>
</body>
</html>
