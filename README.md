[![Noor Edeen Irjan • Cybersecurity & AI Researcher • LinkedIn](banner.svg?v=linkedin-2)](https://www.linkedin.com/in/noor-edeen-irjan-b1b3b7252/)

# Noor Edeen Irjan

**Cybersecurity & AI Researcher** · Palestine · [Portfolio](https://nooredeenirjan.github.io/) · [LinkedIn](https://www.linkedin.com/in/noor-edeen-irjan-b1b3b7252/)

I study how defenders can distinguish suspicious behavior from routine mistakes. My interests include security operations, open-source intelligence (OSINT) and machine learning for anomaly detection.

## Security & OSINT lab

- [Login anomaly detector](https://nooredeenirjan.github.io/review.html#anomaly) — compare a new observation with its three nearest neighbors in a historical sample.
- [File integrity check](https://nooredeenirjan.github.io/review.html#integrity) — verify SHA-256 locally against a trusted reference.

- [Login review](https://nooredeenirjan.github.io/lab.html) — flag repeated failures followed by a successful login.
- [Source ledger](https://nooredeenirjan.github.io/lab.html#sources) — group public references and preserve their original row numbers.

All four tools process inputs locally in your browser. [Source and tests](https://github.com/NoorEdeenIrjan/NoorEdeenIrjan.github.io)

## Research question

**Can an anomaly model reduce false alarms without missing incidents?**

My starting point is a transparent rule. The login tool flags a success after three failures within five minutes. A forgotten password can produce the same pattern. To evaluate an AI model against this baseline, I would compare false alerts at the same detection rate on held-out, labeled events.

The lab includes a nearest-neighbor prototype for counts and a separate rule for event sequences. A controlled comparison on labeled data is still a research proposal.

## Background

- Technical support experience in telecommunications and network infrastructure.

- Computer Information Systems, Information Security track — Al-Quds Open University
- Smart Building Systems diploma — Palestine Polytechnic University

I document assumptions, test boundary cases and write in English and Arabic.
