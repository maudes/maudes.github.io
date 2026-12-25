---
title: "This Site: Two MkDocs Sites into One"
group: "Built Solo"
subgroup: "Shipped Tools"
order: 6.7
description: "My resume and tech notes started as two separate MkDocs sites joined by a link. With AI covering my frontend gap, I rebuilt them as one personal site."
cover: personal_site_hero.webp
thumb: personal_site_card.webp
tags: [ai_assisted, site_migration, astro, static_site, mkdocs, github_actions]
glance:
  - ["Role", "Sole PM, designer & AI-assisted builder"]
  - ["Period", "Jul 2025 – Present"]
  - ["Stack", "Astro, Markdown, GitHub Actions"]
  - ["Status", "Live, the site you are reading"]
lead: "One place for my resume, portfolio and notes. It replaces two MkDocs sites that I set up and maintained by hand, and keeps their old links working."
why:
  title: "Why rebuild?"
  body:
    - "Python is the language I know best, learned through courses and building things, and I use it in almost all my projects. What interests me is the back end: how things link and coordinate. Padding, colours and pixel-level polish do not, and my basic HTML and CSS could not build the front end I had in mind."
    - "I looked at static site generators such as Hugo and Jekyll, but they mostly mean adopting someone else's template, and I could not find one I really liked. So I chose a tool I could fully understand, maintain and adjust myself: MkDocs, built in Python. I built the resume site in July 2025 and a separate tech notes site in January 2026, joined by a hyperlink."
    - "It was not an arbitrary pick among Python tools. MkDocs is made for explaining things, with well-designed handling of text and code snippets. Its community was active, teams such as uv used it for their technical documentation, and its own site is built with it, so clear docs were always there when I wanted to try a new feature or layout. It could not look as polished as I wanted, but it did its job very well and taught me a lot."
callout:
  title: "What changed"
  body: "AI closed the frontend gap. I could finally do what I wanted from the start: one site that presents my professional side, with a modern interface that is not limited to an existing template. The two sites became one in October 2026."
contributions:
  - ["One home", "Resume, portfolio and notes share one repo, one navigation and one visual system, with light and dark modes."]
  - ["Old links kept", "Old /cv and /tech-notes addresses redirect to their new pages, so links already shared still work."]
  - ["Content carried over", "Posts and project pages stayed in Markdown. Six project pages were restructured into one consistent layout."]
decisions:
  - ["Why MkDocs over other tools?", "My content is mostly text, code and explanations, which is what a documentation tool is built for. Active community, clear docs and wide use by real teams made it a tool I could keep learning from."]
  - ["Why not Streamlit?", "I use Streamlit for interactive apps, such as CarePilot and the UI of my WiZ local testing tool, and like its community too. For a site that is mainly about reading and presenting, MkDocs fit better."]
  - ["Why move off Python?", "The reason for staying in Python was being able to write and fix the site myself. With AI writing the frontend code, I can choose by the result I want and spend my time on structure and content."]
  - ["What stayed the same?", "Writing in Markdown, hosting on GitHub Pages and publishing on push. The workflow I already trusted did not need to change."]
phases:
  - ["MkDocs: resume", ["Jul 2025: resume and portfolio on Material for MkDocs"]]
  - ["MkDocs: tech notes", ["Jan 2026: a second site for technical writing", "Linked the two with hyperlinks"]]
  - ["Rebuild", ["Oct 2026: moved both into one Astro site", "Added redirects from the old addresses"]]
  - ["Iteration", ["New palette and optimized images", "New project pages added as work ships"]]
links:
  - { label: "GitHub", url: "https://github.com/maudes/maudes.github.io" }
  - { label: "Old resume repo", url: "https://github.com/maudes/cv" }
  - { label: "Old notes repo", url: "https://github.com/maudes/tech-notes" }
---
