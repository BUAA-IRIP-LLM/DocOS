# DocOS
[ICML 2026] DocOS: A Benchmark for Proactive Document-Guided Actions in GUI Agents

[![ICML 2026 Accepted Badge](https://img.shields.io/badge/ICML%20-2026-4d71a3)]([https://icml.cc/Conferences/2026])

This is the offical repository of **"DocOS: A Benchmark for Proactive Document-Guided Actions in GUI Agents**, which has been accepted to [ICML 2026](https://icml.cc/Conferences/2026).

## 🤖 Introduction
We introduce **Proactive Document-Guided Action** for GUI agents in dynamic, open-web environments, a novel paradigm that mirrors human problem-solving by enabling agents to autonomously search for relevant documentation to resolve long-tailed tasks. To evaluate agents' capability in this paradigm, we propose **DocOS**, a benchmark designed to assess document-guided problem solving in fully interactive environments.
<img src="asset/data_example.jpg" alt="data_example">

## ⭐ Data Collection Pipeline
To construct a scalable and semantically meaningful task set for GUI agents, the data collection pipeline consists of three stages.
- Task Construction: involves defining task instructions, prerequisites, and difficulty levels (Easy, Medium, Hard) based on execution steps.
- Document Collection: utilizes an automated crawler to retrieve and parse official documentation, extracting structured raw information (e.g., instructions, headers).
- Task Filtering: implements a rigorous quality control funnel—validating semantic consistency, unambiguity, and executability—to select 817 high-quality tasks from thousands of candidates.
<img src="asset/data_construction.jpg" alt="data_construction">
