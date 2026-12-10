---
# Leave the homepage title empty to use the site title
title:
date: 2026-05-24
type: landing

header:
  navbar:
    enable: true

sections:
  - block: about.biography
    id: about
    content:
      title: 个人简介
      # Choose a user profile to display (a folder name within `content/authors/`)
      username: admin
    design:
      background:
        image:
          filename: bg-hue.svg

  - block: markdown
    id: news
    content:
      title: 最新动态
      text: |-
        <ul class="news-list">
        <li><span class="news-date">2026.09</span><span class="news-body">关于中国碳中和电力系统“土地—能源”关联的论文发表于 <a href="./publication/natsus2026/"><em>Nature Sustainability</em></a>（共同第一作者）。</span></li>
        <li><span class="news-date">2026.06</span><span class="news-body">获<strong>第十届教育部科学研究优秀成果奖（人文社会科学）二等奖</strong>。</span></li>
        <li><span class="news-date">2026.06</span><span class="news-body">论文 <a href="./publication/nexus2026/"><em>Desert power for the AI era</em></a> 发表于 <em>Nexus</em>（通讯作者）。</span></li>
        <li><span class="news-date">2026.05</span><span class="news-body">论文 <a href="./publication/natenergy2026/"><em>Integrated planning of net-zero power systems for all</em></a> 发表于 <em>Nature Energy</em>。</span></li>
        <li><span class="news-date">2026</span><span class="news-body">获批国家自然科学基金青年科学基金项目（C类），以及福建省、厦门市自然科学基金项目。</span></li>
        <li><span class="news-date">2026</span><span class="news-body">入选福建省高层次人才（C类）、厦门市高层次人才（C类）。</span></li>
        <li><span class="news-date">2026.03</span><span class="news-body">关于林业碳汇动态事后基线的论文发表于 <a href="./publication/est2026/"><em>Environmental Science &amp; Technology</em></a>。</span></li>
        <li><span class="news-date">2025.11</span><span class="news-body">加入中国科学院城市环境研究所，任助理研究员。</span></li>
        </ul>
    design:
      columns: '2'

  - block: markdown
    id: research
    content:
      title: 研究方向
      subtitle: ''
      text: |-
        <div class="research-grid">
        <div class="research-card">
        <div class="research-icon"><i class="fas fa-microchip"></i></div>
        <h3>可持续人工智能与能源系统</h3>
        <p>如何用清洁电力支撑人工智能的快速发展：沙漠离网风光储供能的数据中心布局、全球尺度净零电力系统规划，以及太瓦级风光部署面临的土地约束。</p>
        <p class="research-refs"><em>Nature Energy</em> · <em>Nature Sustainability</em> · <em>Nexus</em></p>
        </div>
        <div class="research-card">
        <div class="research-icon"><i class="fas fa-chart-line"></i></div>
        <h3>碳市场制度设计</h3>
        <p>全国碳市场的总量设定、行业覆盖、配额分配与拍卖、市场稳定机制，以及基于机器学习的排放数据核查方法。</p>
        <p class="research-refs"><em>Resour. Conserv. Recycl.</em> · <em>Climate Policy</em> · 《管理世界》</p>
        </div>
        <div class="research-card">
        <div class="research-icon"><i class="fas fa-tree"></i></div>
        <h3>碳抵消项目质量</h3>
        <p>基于自然的碳信用可信度：林业碳汇基线、泄漏与溢出效应，以及中国 CCER 与加州碳抵消机制的制度设计比较。</p>
        <p class="research-refs"><em>Environ. Sci. Technol.</em> · <em>Commun. Earth Environ.</em> · <em>Adv. Clim. Change Res.</em></p>
        </div>
        </div>
    design:
      columns: '1'

  - block: collection
    id: featured-pub
    content:
      title: 代表性论文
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
      title: 奖项与荣誉
      date_format: "2006"
      items:
        - title: 第十届教育部科学研究优秀成果奖（人文社会科学）著作论文奖二等奖
          organization: 中华人民共和国教育部（省部级）
          date_start: '2026-06-17'
          description: '获奖成果《绿色低碳发展转型中的关键管理科学问题与政策研究》（科学出版社，2023），主要完成人之一。'
        - title: 华人产业生态学会（CSIE）2025年度学术新人奖
          organization: 华人产业生态学会
          date_start: '2025-12-01'
          description: ''
        - title: 福建省高层次人才（C类）
          organization: 福建省
          date_start: '2026-01-01'
          description: ''
        - title: 厦门市高层次人才（C类）
          organization: 厦门市
          date_start: '2026-01-01'
          description: ''
    design:
      columns: '2'
---
