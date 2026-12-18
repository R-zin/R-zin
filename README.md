<div align="center">

```text
 ██████╗  █████╗ ███████╗██╗███╗   ██╗
 ██╔══██╗██╔══██╗╚══███╔╝██║████╗  ██║
 ██████╔╝███████║  ███╔╝ ██║██╔██╗ ██║
 ██╔══██╗██╔══██║ ███╔╝  ██║██║╚██╗██║
 ██║  ██║██║  ██║███████╗██║██║ ╚████║
 ╚═╝  ╚═╝╚═╝  ╚═╝╚══════╝╚═╝╚═╝  ╚═══╝
```

<img src="https://readme-typing-svg.demolab.com?font=JetBrains+Mono&size=18&duration=2800&pause=800&color=A3A3A3&center=true&vCenter=true&width=640&height=40&lines=%24+whoami;razin+%E2%80%94+backend+engineer%2C+in+training;%24+cat+current_obsession.txt;packets%2C+pixels%2C+and+async+pipelines;%24+sudo+hire+razin" alt="terminal" />

<br/>

[![portfolio](https://img.shields.io/badge/%E2%86%97_portfolio-razin--dev.vercel.app-000000?style=for-the-badge&labelColor=ffffff)](https://razin-dev.vercel.app)
[![leetcode](https://img.shields.io/badge/%E2%86%97_leetcode-razin121-000000?style=for-the-badge&labelColor=ffffff)](https://leetcode.com/u/razin121/)
[![linkedin](https://img.shields.io/badge/%E2%86%97_linkedin-razin--mahmood-000000?style=for-the-badge&labelColor=ffffff)](https://www.linkedin.com/in/razin-mahmood/)

<sub>[`man razin`](#-man-razin) · [`ls projects/`](#-ls-projects) · [`pip list`](#-pip-list) · [`top`](#-top) · [`git log`](#-git-log) · [`ping`](#-ping)</sub>

</div>

<br/>

## ▪ man razin

```text
RAZIN(1)                      Kerala Manual                      RAZIN(1)

NAME
       razin — undergrad who makes machines talk to each other

SYNOPSIS
       razin [--backend] [--vision] [--simulate-traffic] [--intern]

DESCRIPTION
       CS student at IIIT Kottayam (2024–2028, CGPA 8.7).
       Happiest when a problem involves queues, sockets, or moving cars.
       Mostly written in Python. Occasionally C++ and Go when
       the problem demands it.

OPTIONS
       --vision            teaching computers to see: YOLOv8, timm,
                           HuggingFace
       --simulate-traffic  VANET research: AODV vs GPSR routing over
                           real Kochi roads, using NS-3 and SUMO
       --intern            currently ON. Seeking SWE internships

SEE ALSO
       GSSoC 2026 (contributor), LeetCode (50 Days Badge 2026)
```

<br/>

## ▪ ls projects/

<sub>▸ each folder opens</sub>

<details>
<summary><code>📁 RoadSynth/</code> &nbsp; <i>turns maps into moving traffic</i></summary>
<br/>

Feed it an OpenStreetMap file, get back vehicle movement that NS-3 can replay. The whole SUMO toolchain runs behind one async API: 74 parameters, 14 cross-field validators.

```mermaid
%%{init: {'theme':'neutral'}}%%
flowchart LR
    A[OSM file] --> B[netconvert]
    B --> C[SUMO]
    C --> D[traceExporter]
    D --> E[NS-3 mobility trace]
```

`FastAPI` `SUMO` `asyncio` `Pydantic v2` &nbsp;→&nbsp; [**open repo**](https://github.com/R-zin/RoadSynth)

</details>

<details>
<summary><code>📁 DevPulse/</code> &nbsp; <i>a heartbeat monitor for containers</i></summary>
<br/>

Watches Docker containers live: resource metrics, alert thresholds, and a CI/CD pipeline on GitHub Actions to keep itself honest.

`FastAPI` `Redis` `Docker` `GitHub Actions` &nbsp;→&nbsp; [**open repo**](https://github.com/R-zin/DevPulse)

</details>

<details>
<summary><code>📁 Playlist-Converter/</code> &nbsp; <i>your taste, portable</i></summary>
<br/>

Migrates playlists between streaming platforms. Track names rarely match across services, so it uses fuzzy matching to find the song you meant.

`FastAPI` `Spotify API` `asyncio.gather` `rapidfuzz` &nbsp;→&nbsp; [**open repo**](https://github.com/R-zin/Playlist-Converter)

</details>

<details>
<summary><code>📁 JanSewa/</code> &nbsp; <i>a robot that stands in the queue for you</i></summary>
<br/>

Drives a browser through Indian government services so citizens skip the repetitive clicking.

`Python` `Selenium` &nbsp;→&nbsp; [**open repo**](https://github.com/R-zin/JanSewa)

</details>

<details>
<summary><code>📁 Public-Infrastructure-Monitoring/</code> &nbsp; <i>the news, filtered for potholes</i></summary>
<br/>

Reads RSS feeds from news outlets and flags stories about broken infrastructure as they appear.

`Python` `RSS` `NLP` &nbsp;→&nbsp; [**open repo**](https://github.com/R-zin/Public-Infrastructure-Monitoring)

</details>

<br/>

## ▪ pip list

<sub>▸ pick a shelf</sub>

<details open>
<summary><b>daily drivers</b></summary>
<br/>

[![skills](https://skillicons.dev/icons?i=py,cpp,go,fastapi,postgres,redis,kafka,docker,nginx&perline=9&theme=dark)](https://skillicons.dev)

</details>

<details>
<summary><b>front of house &amp; model room</b></summary>
<br/>

[![skills](https://skillicons.dev/icons?i=react,ts,tailwind,pytorch,git,linux,vscode&perline=7&theme=dark)](https://skillicons.dev)

</details>

<details>
<summary><b>side quests</b></summary>
<br/>

`LangChain` · `LangGraph` · `MongoDB` · `NS-3` · `SUMO` · `Pydantic v2` · `asyncpg` · `GitHub Actions`

</details>

<br/>

## ▪ top

<div align="center">

<img height="170" src="https://github-readme-activity-graph.vercel.app/graph?username=R-zin&layout=compact&hide_border=true&bg_color=000000&color=ffffff&line=ffffff&point=ffffff&title_color=ffffff&area=true&area_color=ffffff" alt="activity" />

<br/>

<img src="https://streak-stats.demolab.com?user=R-zin&theme=dark&hide_border=true&background=000000&stroke=404040&ring=ffffff&fire=ffffff&currStreakNum=ffffff&sideNums=ffffff&currStreakLabel=ffffff&sideLabels=a3a3a3&dates=737373" alt="streak" />

</div>

<details>
<summary><b>$ leetcode --stats</b></summary>
<br/>

<div align="center">

<img src="https://leetcard.jacoblin.cool/razin121?theme=dark&font=JetBrains+Mono&ext=heatmap&border=0&radius=0" alt="leetcode" />

</div>

```text
badge      50 Days Badge 2026
language   Python3
strongest  Dynamic Programming · Hash Table · Trees · Two Pointers
```

</details>

<br/>

## ▪ git log

```text
* 2028  ░░░░░░░░░░  B.Tech, CS — IIIT Kottayam (planned)
* 2026  ██████████  GSSoC contributor · VANET research · 50 Days Badge
* ····  ██████████  certs: AWS Cloud Technical Essentials · Nginx Fundamentals
* 2024  ██████████  git init — joined IIIT Kottayam
```

<details>
<summary><b>$ git show --stat open-source</b></summary>
<br/>

**GSSoC 2026**, GirlScript Summer of Code. Sending pull requests, triaging issues, and working across open-source Python and web projects.

[![GSSoC](https://img.shields.io/badge/GSSoC_2026-contributor-000000?style=for-the-badge&labelColor=ffffff)](https://gssoc.girlscript.tech)

</details>

<br/>

## ▪ ping

```text
$ ping razin
64 bytes from kerala: icmp_seq=1 ttl=64 time=open to chat
```

Open to **SWE internships** — [portfolio](https://razin-dev.vercel.app) · [linkedin](https://www.linkedin.com/in/razin-mahmood/)

<br/>

<div align="center">

<img src="https://quotes-github-readme.vercel.app/api?type=horizontal&theme=dark&quote=First%20solve%20the%20problem%2C%20then%20write%20the%20code.&author=John%20Johnson" alt="quote" />

<br/><br/>

![views](https://komarev.com/ghpvc/?username=R-zin&color=ffffff&labelColor=000000&style=flat-square&label=VISITORS)

<sub><code>exit 0</code></sub>

</div>
