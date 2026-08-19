# LangGraph Tutorial

![Python](https://img.shields.io/badge/python-3.12-blue)
![LangGraph](https://img.shields.io/badge/LangGraph-learning-orange)
![Status](https://img.shields.io/badge/status-in%20progress-green)

Learning [LangGraph](https://langchain-ai.github.io/langgraph/) from scratch — a set of notebooks going from a single LLM call to multi-node graphs with conditional routing and feedback loops.

## Notebooks

| # | Notebook | What it covers |
|---|----------|-----------------|
| 0 | [`0_testinstallation.ipynb`](0_testinstallation.ipynb) | Verifying LangGraph and dependencies are installed correctly |
| 1 | [`1_bmi_workflow.ipynb`](1_bmi_workflow.ipynb) | First graph — a single node computing BMI from weight and height |
| 2 | [`2_simple_llm_workflow.ipynb`](2_simple_llm_workflow.ipynb) | Wrapping a single LLM call (question → answer) inside a graph node |
| 3 | [`3_prompt_chaining.ipynb`](3_prompt_chaining.ipynb) | Sequential graph — chaining multiple LLM prompts, output of one feeding the next |
| 4 | [`4_batsman_workflow.ipynb`](4_batsman_workflow.ipynb) | Multi-node graph computing cricket batting stats from raw numbers |
| 5 | [`5_upsc_eassy_workflow.ipynb`](5_upsc_eassy_workflow.ipynb) | Essay generation and evaluation as separate graph nodes |
| 6 | [`6_QUADRATIC_EQUATION.ipynb`](6_QUADRATIC_EQUATION.ipynb) | Conditional edges — routing to different nodes based on discriminant |
| 7 | [`7_review_reply_workflow.ipynb`](7_review_reply_workflow.ipynb) | Sentiment analysis on a review, with an automated reply generated from it |
| 8 | [`8_post_generator.ipynb`](8_post_generator.ipynb) | Tweet generator with a **generate → evaluate → optimize** loop that iterates until the tweet is approved |

## What I'm learning

- **State** — the shared dictionary (`TypedDict`) that flows through every node, carrying data from one step to the next
- **Nodes & edges** — wrapping functions/LLM calls as graph nodes and wiring them together with `add_edge`
- **Conditional edges** — routing to different nodes based on the current state (`add_conditional_edges`)
- **Structured output** — forcing LLM responses into a fixed schema (via Pydantic + `with_structured_output`) instead of parsing free text
- **Feedback loops** — looping a graph back on itself (e.g. generate → evaluate → optimize → evaluate again) until a condition is met

## Setup

1. Clone the repo:
   ```bash
   git clone https://github.com/aryan05-singh/langgraph.git
   cd langgraph
   ```

2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv myenv
   source myenv/bin/activate
   pip install langgraph langchain-google-genai python-dotenv
   ```

3. Create a `.env` file in the root directory with your API key:
   ```
   GOOGLE_API_KEY=your_key_here
   ```

4. Open any notebook in Jupyter and run the cells top to bottom.

## Tech Stack

- [LangGraph](https://langchain-ai.github.io/langgraph/) — graph-based orchestration for LLM workflows
- [LangChain](https://python.langchain.com/) — LLM integrations
- Google Gemini (`langchain-google-genai`) — LLM provider
- Python 3.12
