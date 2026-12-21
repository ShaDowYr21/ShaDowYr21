<img width="100%" src="./studio.gif" alt="Jalaj Parashar, AI benchmark engineer working on data engineering and robotics. A pixel art coding studio at night.">

<p align="center">
  <a href="https://www.linkedin.com/in/jalaj-parashar-561439239/"><img width="32%" src="./linkedin.svg" alt="LinkedIn"></a>
  <a href="https://shadowyr21.github.io/gem-automation-tool/"><img width="32%" src="./demo.svg" alt="Try my GeM catalogue demo"></a>
  <a href="https://leetcode.com/u/shadowyrr/"><img width="32%" src="./leetcode.svg" alt="LeetCode"></a>
</p>

I build benchmarks for coding agents. When a score looks wrong, I replay the run. **Did the agent miss a requirement, or did the grader miss a valid solution?**

<img src="./numbers.svg" width="100%" alt="Mercor: 140+ hours reviewing benchmarks and four of four data engineering tasks merged. Handshake: 20 Terminal-Bench submissions.">

## 01 · Can you fix the inventory?

West sends four units to East at 10:00. The transfer is immediate. Each warehouse counts its stock at a different time.

<img width="100%" src="./transfer.svg" alt="West counts at 11:00. Four units move from West to East at 10:00. East counts at 09:00.">

**Which count needs adjusting?** Pick an answer.

<details>
<summary><b>A</b> &nbsp; Subtract four from West</summary>

West counted at 11:00, an hour after the goods left. Subtracting four again would record the same shipment twice.

</details>

<details>
<summary><b>B</b> &nbsp; Add four to East</summary>

**Exactly.** East counted at 09:00, before the delivery. West’s count already reflects the transfer. Each warehouse needs its own cutoff.

[See the full PipelineBench task and tests](https://github.com/joakimarvidsson/pipelinebench/pull/9)

</details>

<details>
<summary><b>C</b> &nbsp; Adjust both warehouses</summary>

That would work if both counts happened before the transfer. Here it leaves West four units short. This is the bug I wanted the test to catch.

</details>

## 02 · Would you trust this score?

Two runs share a results folder. The first earns a perfect score. The second finishes with three unresolved criteria.

<img src="./grader.svg" width="100%" alt="Run one saved 1.000. Run two has three unresolved criteria. The file still says 1.000.">

<details>
<summary><b>Keep the score</b> &nbsp; The file looks valid</summary>

The file contains a valid number, but it came from the first run. A grader has to check which run produced the evidence.

</details>

<details>
<summary><b>Clear the old score</b> &nbsp; See the result after my fix</summary>

<img width="100%" src="./fixed.svg" alt="After the fix the stale reward file is gone, the latest diagnostics remain and the regression test passes.">

The second run never produced a score. The file belongs to the first run. Returning zero would also be misleading because a failed evaluation tells us nothing about the agent’s performance.

I tested this with a mock judge in both batch and individual modes. The regression failed before the fix. All 190 tests in the three suites I ran passed afterwards. [Read the Gandalf patch](https://github.com/Handshake-AI-Research/gandalf-the-grader/pull/50/files).

</details>

## 03 · When does a touch become a grasp?

A hand brushes a coffee cup, then grasps a knife and a jam jar. **Would you label the cup?**

<img width="100%" src="./grasp.svg" alt="Illustrated annotation timeline showing one brief touch on the cup, followed by grasps of the knife and the jam jar.">

<details>
<summary><b>See how I review the footage</b></summary>

I’d leave the cup out of the grasp labels. I replay the frames just after contact. The fingers keep moving past the cup. They close around the knife and then the jar. Labelling the cup as a grasp would teach the robot a step the person never took.

I used Python and Pandas to organise action boundaries, PostgreSQL to trace labels back to segments and Matplotlib to inspect coverage.

</details>

## Open source contributions

| Pull request | What I changed |
| --- | --- |
| [Handshake · Gandalf #50](https://github.com/Handshake-AI-Research/gandalf-the-grader/pull/50) | Cleared an old reward when a fresh grading attempt exhausts its retries. |
| [Harbor · ATIF #44](https://github.com/harbor-framework/atif/pull/44) | Recovered parent IDs so a Codex subagent log doesn’t look like a second main session. |
| [Turing · SWE-Bench++ #7](https://github.com/TuringEnterprises/SWE-Bench-plus-plus/pull/7) | Fixed report regeneration so it reads the test log produced after applying the patch. |

<details>
<summary><b>More projects</b> &nbsp; Loans, shipments and a live catalogue tool</summary>

- [BankerToolBench](https://github.com/Handshake-AI-Research/bankertoolbench/pull/17) · I checked a monthly loan balance calculation with an independent formula and tested loans exactly 30 and 90 days overdue.
- [Shipment reconciliation](https://github.com/scaleapi/terminal-bench-3-public/pull/1) · I matched invoice revisions to shipment scans and tested the program on a second manifest.
- [GeM seller preparation tool](https://github.com/ShaDowYr21/gem-automation-tool) · My independent browser tool flags missing catalogue data and exports drafts to CSV. [Try it live](https://shadowyr21.github.io/gem-automation-tool/).

</details>

## Where I’ve worked

**Mercor · Benchmark Engineer & Reviewer**  
I’ve spent **140+ hours** reviewing benchmarks and tracing unexpected scores. All **four data engineering tasks** I authored were merged. I also help authors debug their graders during office hours.

**Handshake AI · AI Fellow**  
I submitted **20 Terminal-Bench tasks** across 12 technical areas, with Docker environments, Python reference solutions and automated checks. I also completed 82 localisation tasks from English into Hindi, all accepted.

**GiantMind Solutions · Robotics Data Reviewer**  
I started as an annotator and became a reviewer. I spent **120 hours** working with footage from wearable cameras and trained **eight annotators** to resolve ambiguous actions.

<details>
<summary><b>Ethara AI, education and tools</b></summary>

At **Ethara AI**, I reviewed 1,500+ images, 300+ videos and 50+ audio samples, and mentored four interns in model evaluation.

**B.Tech in Computer Science and Engineering** · UIT RGPV, Shivpuri · 2022–2026

**Tools** · Python, SQL, PostgreSQL, Pandas, Docker, Harbor, Linux, Git, Bash, JavaScript and TypeScript.

</details>

---

**Open to paid work** in AI evaluation, Python tooling and data engineering. [Let's talk on LinkedIn ↗](https://www.linkedin.com/in/jalaj-parashar-561439239/).
