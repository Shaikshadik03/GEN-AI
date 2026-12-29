# n8n + Google Gemini — Student Information Assistant (ReAct Framework)

## What is This Tool?
This project uses **n8n** and **Google Gemini** (`models/gemini-3.8-flash`) to implement a **ReAct (Reasoning + Acting)** AI agent that looks up student records and performs attendance calculations.

## What I Learned
- Applying the ReAct framework so the agent reasons step-by-step and decides which tool to call.
- Combining a custom JavaScript lookup tool (`student_information_lookup`) with a `calculator` tool for reliable numeric answers.
- Tuning temperature (`0.2`) and memory window (`10`) for factual Q&A.

## What I Built
- **Workflow:** *Student Information Assistant using ReAct Framework*
- **Key Components:**
  - `Student Chat` (last-node mode)
  - `ReAct Student Agent` (`models/gemini-3.8-flash`, temp `0.2`)
  - `Simple Memory` (window `10`)
  - `student_information_lookup` (JS Code Tool) + `calculator`
- **Test Case Verified:** `30/44` = `68.18%` attendance; calculated `12` more classes needed to reach `42/56 = 75%`.
- **Workflow JSON:** [`Student Information Assistant using ReAct Framework.json`](./Student%20Information%20Assistant%20using%20ReAct%20Framework.json)
- **Google Drive Link:** https://drive.google.com/file/d/18QlvnO35QDJ_qCvuqvDHVcPv_mQIJJ3o/view?usp=sharing
