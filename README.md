<img src="./assets/night-shift.webp" alt="Ankit Sharma — Backend &amp; Platform Engineer" width="100%">

I'm **Ankit**, an SMTS at Salesforce in Bengaluru. I build backend systems and the open-source tools I reach for when the pager goes off at 3 a.m.

[**Portfolio**](https://beingmartinbmc.github.io/Portfolio/#/) · [**LinkedIn**](https://www.linkedin.com/in/ankit-sharma-5b1b35158/) · [**npm**](https://www.npmjs.com/~beingmartinbmc) · [**Repositories**](https://github.com/beingmartinbmc?tab=repositories)

<p>
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/beingmartinbmc/beingmartinbmc/output/pacman-contribution-graph-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/beingmartinbmc/beingmartinbmc/output/pacman-contribution-graph.svg">
    <img src="https://raw.githubusercontent.com/beingmartinbmc/beingmartinbmc/output/pacman-contribution-graph.svg" alt="Pac-Man chasing ghosts across my GitHub contributions" width="100%">
  </picture>
</p>

<details>
<summary><strong>03:12 &nbsp;·&nbsp; Play the on-call game</strong></summary>

Checkout's `p99` latency just jumped from **180 ms to 8 seconds**. Errors are climbing. What do you do first?

<details>
<summary>Restart the pods</summary>

Latency drops. You go back to bed. At **04:40** the pager goes off again.

<details>
<summary>Restart them again</summary>

**The restart loop.** Three restarts later, the evidence is gone. Next time, check the health and memory metrics with [node-actuator-lite](https://www.npmjs.com/package/node-actuator-lite) first.

</details>

<details>
<summary>Compare heap snapshots before restarting</summary>

**Leak found.** Closed connections are still reachable through a map that never shrinks. [node-observability-lite](https://www.npmjs.com/package/node-observability-lite) gives you heap dumps and request timelines to investigate.

</details>
</details>

<details>
<summary>Open the dashboard</summary>

<details>
<summary>Requests are piling up and event loop lag is spiking</summary>

**Blocked.** A synchronous call is holding up every request behind it. [node-eventloop-watchdog](https://www.npmjs.com/package/node-eventloop-watchdog) captures stack traces during stalls.

</details>

<details>
<summary>There is no dashboard</summary>

**Flying blind.** You're matching timestamps across six log files. [node-request-trace](https://www.npmjs.com/package/node-request-trace) puts each request on a timeline so you can see where it waited.

</details>
</details>

<details>
<summary>Check what shipped</summary>

<details>
<summary>200 commits, most of them called “Merge pull request”</summary>

**Found it.** You filter by path and deploy time in [Git History UI](https://www.npmjs.com/package/git-history-ui). A timeout default changed in a file rename. Reverting that line brings checkout back.

<details>
<summary>One last commit looks odd…</summary>

**Secret unlocked.** You read the log all the way to the end. [Here's the rest of my toolbox.](https://www.npmjs.com/~beingmartinbmc)

</details>
</details>

<details>
<summary>One commit, 400 files, “small fix”</summary>

**It was never a small fix.** You roll back the deploy. Tomorrow, [roastcode](https://www.npmjs.com/package/roastcode) gets first crack at that diff.

</details>
</details>
</details>

## Developer tools

<a href="https://github.com/beingmartinbmc/git-history-ui"><img align="left" src="./assets/git-history-ui.webp" width="52" alt=""><strong>Git History UI</strong></a> · [npm](https://www.npmjs.com/package/git-history-ui)<br>*What changed?* Trace a line of code to its commit.

<a href="https://github.com/beingmartinbmc/jambavan"><img align="left" src="./assets/jambavan.webp" width="52" alt=""><strong>Jambavan</strong></a> · [npm](https://www.npmjs.com/package/jambavan)<br>*Seen this bug?* Help coding agents recall past fixes.

<a href="https://github.com/beingmartinbmc/node-observability-lite"><img align="left" src="./assets/node-observability-lite.webp" width="52" alt=""><strong>node-observability-lite</strong></a> · [npm](https://www.npmjs.com/package/node-observability-lite)<br>*Why so slow?* Trace requests and spot event loop stalls.

<details>
<summary><strong>More packages</strong></summary>

- [node-actuator-lite](https://www.npmjs.com/package/node-actuator-lite) adds health checks, heap dumps, and Prometheus metrics.
- [node-request-trace](https://www.npmjs.com/package/node-request-trace) shows where each request spends its time.
- [node-eventloop-watchdog](https://www.npmjs.com/package/node-eventloop-watchdog) captures stack traces when the event loop stalls.
- [pravaah](https://www.npmjs.com/package/pravaah) processes Excel, CSV, and JSONL files in Node.js.
- [eli5](https://repo1.maven.org/maven2/io/github/beingmartinbmc/eli5/1.0.4/) adds plain-language explanations to Java documentation.
- [readme-cinema](https://www.npmjs.com/package/readme-cinema) turns a README into a terminal presentation.
- [roastcode](https://www.npmjs.com/package/roastcode) roasts your commits and diffs.
- [meme-as-a-service](https://www.npmjs.com/package/meme-as-a-service) generates memes through an API.

</details>

## Try in your browser

- [**Algorithm Atlas**](https://beingmartinbmc.github.io/algorithm-visualizer/) · [Source](https://github.com/beingmartinbmc/algorithm-visualizer)<br>Step through an algorithm with your own input.
- [**DateSense**](https://beingmartinbmc.github.io/DateSense/) · [Source](https://github.com/beingmartinbmc/DateSense)<br>Try a sample dating chat and see what the AI would text back.
- [**Epic**](https://beingmartinbmc.github.io/epic/) · [Source](https://github.com/beingmartinbmc/epic)<br>Explore a question through sacred texts in different languages.
