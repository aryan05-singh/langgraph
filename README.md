# LangGraph Tutorial

My learning notebooks while exploring [LangGraph](https://langchain-ai.github.io/langgraph/) — building LLM-powered workflows and agents step by step.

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

4. Open any notebook in Jupyter and run the cells.

## Notebooks

| # | Notebook | Description |
|---|----------|-------------|
| 0 | `0_testinstallation.ipynb` | Basic setup check — verifying LangGraph and dependencies are installed correctly |
| 1 | `1_bmi_workflow.ipynb` | Simple single-node graph to calculate BMI from weight and height |
| 2 | `2_simple_llm_workflow.ipynb` | Basic LLM call wrapped in a LangGraph node — question in, answer out |
| 3 | `3_prompt_chaining.ipynb` | Sequential graph with multiple nodes chaining prompts together |
| 4 | `4_batsman_workflow.ipynb` | Multi-node workflow computing cricket batting stats |
| 5 | `5_upsc_eassy_workflow.ipynb` | Essay generation and evaluation workflow |
| 6 | `6_QUADRATIC_EQUATION.ipynb` | Graph with conditional edges to solve quadratic equations |
| 7 | `7_review_reply_workflow.ipynb` | Sentiment analysis on reviews with automated reply generation |
| 8 | `8_post_generator.ipynb` | Tweet generator with a generate → evaluate → optimize feedback loop |

## Tech Stack

- [LangGraph](https://langchain-ai.github.io/langgraph/) — graph-based orchestration for LLM workflows
- [LangChain](https://python.langchain.com/) — LLM integrations
- Google Gemini (`langchain-google-genai`) — LLM provider
- Python 3.12
