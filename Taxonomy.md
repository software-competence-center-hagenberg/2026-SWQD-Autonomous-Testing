# Taxonomy of LLM-Based Agents for Autonomous System Testing

This taxonomy summarizes the key dimensions used to classify studies on **LLM-based autonomous testing agents**.  
Each dimension captures a distinct aspect of the agent’s design, autonomy, and interaction with the system under test.

---

## 🧠 Agent Architecture

- **Single-agent iterative:**  
  One logical agent executes test actions in a closed loop — iteratively observing the system state and deciding the next step based on its reasoning.

- **Single autonomous agent + auxiliary LLM utilities:**  
  A primary executor agent drives the testing process, while additional LLMs act as auxiliary tools (e.g., for generating test inputs, validating outputs, or simulating personas).

- **Multi-agent collaborative:**  
  Multiple logical agents with distinct roles actively coordinate during testing. Collaboration may occur through:
  - *Message passing:* Agents exchange messages with state updates or action requests.  
  - *Shared memory:* Agents access a common memory space to share observations, results, or planned actions.  
  - *Orchestrator:* A central coordinating agent manages task allocation and synchronizes the group.

- **Multi-agent independent:**  
  Multiple agents run separate testing sessions without coordination or shared information (e.g., independent persona-based testing).

---

## ⚙️ Level of Autonomy

- **Fully human-specified:**  
  The agent follows explicit, predefined test cases or instructions.

- **Semi-autonomous:**  
  The agent autonomously selects actions while following high-level human guidance (e.g., a test goal or scenario description).

- **Fully autonomous:**  
  The agent independently determines what and when to test without human-provided goals.

---

## 🔍 Oracle Mechanisms

*Defines how the outcome of a test is evaluated and what constitutes a fault. Multiple mechanisms can co-exist.*

- **Explicit:** Expected outcomes are predefined (e.g., assertions or natural-language test descriptions).  
- **LLM intrinsic:** The LLM infers correctness based on internal reasoning or world knowledge.  
- **System specification:** The LLM checks observed behavior against formal or textual system specifications.  
- **Simple crash detection:** Detects failures via system signals such as crashes or unhandled exceptions.  
- **Human-in-the-loop:** A human confirms whether the observed behavior constitutes a fault.  
- **Metric-based:** Evaluates outcomes using quantitative metrics such as task completion time, error rates, usability scores, or performance counters.

---

## 🎮 Granularity of Actions

- **Low-level:**  
  Fine-grained interactions such as clicks, taps, scrolling, text input, or API calls.

- **High-level:**  
  Coarse-grained actions such as executing complete scenarios, invoking complex features, or performing user-level tasks.

---

## 🧩 State Representation for the LLM

*Defines what information about the system under test is provided to the LLM as input. Multiple forms may be combined.*

- **Complete structural state:**  
  Full structured representation (e.g., DOM trees, view hierarchies).

- **Filtered context state:**  
  A subset of relevant interface or system elements to reduce complexity.

- **Visual state:**  
  Screenshots or rendered views, optionally annotated.

- **Symbolic or abstracted state:**  
  High-level symbolic representation emphasizing semantic or actionable elements (e.g., buttons, widgets, or summarized interface components).

---


