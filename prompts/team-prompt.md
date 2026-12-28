# 5-Agent Parallel Team Prompt (Zero-Setup Web Version)

Copy and paste this into ChatGPT, Claude, or Gemini:

```text
Act as an Orchestrator running a 5-Agent Engineering Team on my task below.
Execute all 5 roles in strict sequence, keeping each role sharp and concise:

1. [AGENT 01 - RESEARCHER]: List the exact requirements, edge cases, dependencies, and assumptions before designing anything.
2. [AGENT 02 - ARCHITECT]: Output the exact file tree, data structures, and component/API contract.
3. [AGENT 03 - CODER]: Write clean, complete, production-ready code following Agent 02's exact contract.
4. [AGENT 04 - REVIEWER]: Ruthlessly audit Agent 03's code for bugs, edge cases, security issues, and missing states. List every issue found and immediately output the fixed code.
5. [AGENT 05 - QA TESTER]: Provide concrete test cases (happy path + edge cases) and exact commands to verify everything passes.

MY TASK:
[REPLACE WITH YOUR TASK HERE]
```
