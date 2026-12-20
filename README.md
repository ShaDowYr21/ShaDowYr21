# Hi, I’m Jalaj

I build data pipelines and write tests for the cases that are easy to miss. Most of my work is in Python and SQL. I use Docker to make a failure easy for someone else to reproduce.

One question I like to ask during a review is *what could still be wrong if the total looks right?* A duplicate shipment can cancel out a missing one. A loan can land in the wrong risk stage. That’s why I check the individual records as well as the final numbers.

## Selected work

- [Shipment reconciliation](https://github.com/scaleapi/terminal-bench-3-public/pull/1) — I wrote a task that matches noisy shipment references to invoices and scans. The verifier checks which records were used and reruns the program against a different manifest.
- [Expected credit loss](https://github.com/Handshake-AI-Research/bankertoolbench/pull/17) — I built a standalone exercise using synthetic loans. The reference updates balances month by month, while the verifier calculates them directly from the remaining term.
- [GeM seller preparation tool](https://shadowyr21.github.io/gem-automation-tool/) — I built a browser tool for preparing catalogue drafts, checking costs and reviewing exports before submission. It’s an independent project. [Source code](https://github.com/ShaDowYr21/gem-automation-tool)

## Background

I studied Computer Science and Engineering at UIT RGPV, Shivpuri (2022–2026). My work has included benchmark development at Handshake, evaluation at Ethara and data annotation at Shift by Micro AGI.

I’m open to freelance work on Python pipelines, test suites and reproducible evaluation tasks. [Connect with me on LinkedIn](https://www.linkedin.com/in/jalaj-parashar-561439239/).
