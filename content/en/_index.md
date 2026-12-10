---
# Leave the homepage title empty to use the site title
title:
date: 2022-10-24
type: landing

header:
  navbar:
    enable: true

sections:
  - block: about.biography
    id: about
    content:
      title: About Me
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
    design:
      background:
        image:
          filename: bg-hue.svg

  - block: markdown
    id: news
    content:
      title: News
      text: |-
        <ul class="news-list">
        <li><span class="news-date">Sep 2026</span><span class="news-body">Our paper on the land–energy nexus of China's carbon-neutral power system is published in <a href="./publication/natsus2026/"><em>Nature Sustainability</em></a> (co-first author).</span></li>
        <li><span class="news-date">Jun 2026</span><span class="news-body">Received the <strong>Second Prize of the 10th Ministry of Education Award for Outstanding Achievements in Scientific Research (Humanities and Social Sciences)</strong>.</span></li>
        <li><span class="news-date">Jun 2026</span><span class="news-body"><a href="./publication/nexus2026/"><em>Desert power for the AI era</em></a> is published in <em>Nexus</em> (corresponding author).</span></li>
        <li><span class="news-date">May 2026</span><span class="news-body"><a href="./publication/natenergy2026/"><em>Integrated planning of net-zero power systems for all</em></a> is published in <em>Nature Energy</em>.</span></li>
        <li><span class="news-date">2026</span><span class="news-body">Awarded the NSFC Young Scientists Fund (Category C), plus grants from the Fujian Provincial and Xiamen Natural Science Foundations.</span></li>
        <li><span class="news-date">2026</span><span class="news-body">Recognized as a Fujian Provincial and Xiamen Municipal High-Level Talent (Category C).</span></li>
        <li><span class="news-date">Mar 2026</span><span class="news-body">Our work on dynamic ex-post baselines for forest carbon offsets is published in <a href="./publication/est2026/"><em>Environmental Science &amp; Technology</em></a>.</span></li>
        <li><span class="news-date">Nov 2025</span><span class="news-body">Joined the Institute of Urban Environment, Chinese Academy of Sciences, as an Assistant Professor.</span></li>
        </ul>
    design:
      columns: '2'

  - block: markdown
    id: research
    content:
      title: Research
      subtitle: ''
      text: |-
        <div class="research-grid">
        <div class="research-card">
        <div class="research-icon"><i class="fas fa-microchip"></i></div>
        <h3>Sustainable AI &amp; Energy Systems</h3>
        <p>How to power the AI boom with clean electricity: siting data centers with off-grid desert renewables, planning net-zero power systems at global scale, and the land constraints of terawatt-scale wind and solar.</p>
        <p class="research-refs"><em>Nature Energy</em> · <em>Nature Sustainability</em> · <em>Nexus</em></p>
        </div>
        <div class="research-card">
        <div class="research-icon"><i class="fas fa-chart-line"></i></div>
        <h3>Carbon Market Design</h3>
        <p>Cap setting, sectoral coverage, allowance allocation and auctioning, market stability mechanisms, and machine-learning tools for emissions data verification in China's national ETS.</p>
        <p class="research-refs"><em>Resour. Conserv. Recycl.</em> · <em>Climate Policy</em> · <em>Management World</em></p>
        </div>
        <div class="research-card">
        <div class="research-icon"><i class="fas fa-tree"></i></div>
        <h3>Carbon Offset Integrity</h3>
        <p>Credibility of nature-based carbon credits: forest offset baselines, leakage and spillovers, and how institutional design in China's CCER and California's offset program safeguards integrity.</p>
        <p class="research-refs"><em>Environ. Sci. Technol.</em> · <em>Commun. Earth Environ.</em> · <em>Adv. Clim. Change Res.</em></p>
        </div>
        </div>
    design:
      columns: '1'

  - block: collection
    id: featured-pub
    content:
      title: Selected Publications
      filters:
        folders:
          - publication
        featured_only: true
      count: 8
    design:
      columns: '2'
      view: citation

  - block: accomplishments
    id: honors
    content:
      title: Honors & Awards
      date_format: "2006"
      items:
        - title: Second Prize, Ministry of Education Award for Outstanding Achievements in Scientific Research (Humanities and Social Sciences)
          organization: Ministry of Education of China (10th edition, provincial/ministerial level)
          date_start: '2026-06-17'
          description: 'For the monograph <em>Key Management Science Issues and Policy Research in the Green and Low-Carbon Development Transition</em> (Science Press, 2023); one of the main contributors.'
        - title: Academic Newcomer Award (2025)
          organization: Chinese Society for Industrial Ecology (CSIE)
          date_start: '2025-12-01'
          description: ''
        - title: Fujian Provincial High-Level Talent (Category C)
          organization: Fujian Province
          date_start: '2026-01-01'
          description: ''
        - title: Xiamen Municipal High-Level Talent (Category C)
          organization: Xiamen
          date_start: '2026-01-01'
          description: ''
    design:
      columns: '2'
---
