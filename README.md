# portfolio.kiatlun.com

Tan Kiat Lun's project portfolio. Plain HTML and CSS, no build step.

Pages:
- `index.html`: Home (network board, AI1 preview, links to the two project pages)
- `workflows.html`: AI workflows (AI1, AI2, AI3, AI4)
- `builds.html`: Websites and apps (WB1, WB2, WB3, AP1)
- `work-with-me.html`: the three "exits" for businesses, schools and hiring teams

Adding a project: copy one `<article class="route">` block on the right page, then add a row to the "Lines on this network" list in `index.html`.
The whole look lives in `styles.css`; line colours are at the top. The header and footer are repeated on each page, so change all four if you edit them.

Deploy: push to GitHub, import the repo in Vercel (Framework preset: Other), add the domain `portfolio.kiatlun.com`.
