<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/hero-still.svg">
  <img width="100%" src="assets/hero.svg" alt="Vibhu. Full-stack developer, exploring AI. Four cars race around a circuit with the name painted in the middle.">
</picture>
</p>

I build web apps end to end, and lately I've been building multiplayer games and the pipelines that ship them. I'm also learning my way through machine learning, RAG and agentic AI. More of my web projects are at [@vibhu0055](https://github.com/vibhu0055).

## Lab Games

A multiplayer arcade made for the PCs on a lab network. Open the link, pick a game, and you're in with everyone else. Here they are in action:

<p align="center">
  <a href="https://github.com/lastnamefirstname2027-byte/classgame/blob/main/deathrace.py"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/death-race-still.webp"><img width="272" src="assets/death-race.webp" alt="Death Race gameplay: three armed cars fight for position on a lava circuit"></picture></a>
  <a href="https://github.com/lastnamefirstname2027-byte/classgame/blob/main/carball.py"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/car-soccer-still.webp"><img width="272" src="assets/car-soccer.webp" alt="Car Soccer gameplay: the blue team scrambles the ball in for a goal"></picture></a>
  <a href="https://github.com/lastnamefirstname2027-byte/classgame/blob/main/tankarena.py"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/tank-arena-still.webp"><img width="272" src="assets/tank-arena.webp" alt="Tank Arena gameplay: a green tank fights the Mothership boss"></picture></a>
</p>

- **Death Race**: 2 to 8 drivers, three circuits, and mystery boxes full of missiles, mines and nitro.
- **Car Soccer**: 1v1 up to 4v4, with bots to fill the empty seats.
- **Tank Arena**: level up, pick a tank class, hunt bounties and team up on the boss.

The server is plain Python with no packages to install. It runs the physics for every match and streams it to the browsers over WebSockets, so everyone sees the same game.

```bash
git clone https://github.com/lastnamefirstname2027-byte/classgame
cd classgame && python3 server.py
```

### How an update reaches the lab

<p>
<picture>
  <source media="(prefers-reduced-motion: reduce)" srcset="assets/pipeline-still.svg">
  <img width="100%" src="assets/pipeline.svg" alt="A car drives the deployment route: git push, Jenkins, Docker Hub, Kubernetes, lab PCs">
</picture>
</p>

Jenkins builds the image, pushes it to Docker Hub and rolls it out on Kubernetes. The whole route is in the [Jenkinsfile](https://github.com/lastnamefirstname2027-byte/classgame/blob/main/Jenkinsfile).

## What I work with

<table>
<tr><td><b>Languages</b></td><td>Python, JavaScript, Java, SQL</td></tr>
<tr><td><b>Web</b></td><td>React, Vite, Tailwind CSS, Node.js, Express, PostgreSQL</td></tr>
<tr><td><b>Real time</b></td><td>WebSockets, HTML canvas</td></tr>
<tr><td><b>Shipping</b></td><td>Docker, Jenkins, Kubernetes, Linux, Git</td></tr>
<tr><td><b>AI and data</b></td><td>NumPy, pandas, Gemini API</td></tr>
<tr><td><b>Learning now</b></td><td>Deep learning, RAG, agentic AI</td></tr>
</table>

## More projects

- [**MindMeals**](https://github.com/vibhu0055/Mind-Meals): school nutrition and health management, built with React, Express and PostgreSQL.
- [**AssetHub**](https://github.com/vibhu0055/AssetHub): crypto and stock tracker with portfolio insights. [Try it live](https://vibhu0055.github.io/AssetHub/).
- [**Portfolio Tracker**](https://github.com/vibhu0055/Portfolio-tracker): investment and profit/loss dashboard. [Try it live](https://vibhu0055.github.io/Portfolio-tracker/).
- [**Repo Metrics**](https://github.com/vibhu0055/Repo-Metrics): analytics for any GitHub repository.
