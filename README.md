# MiniShop

MiniShop is a simulated e-commerce customer support agent. It uses fictional orders, mock tools for order lookup and store policy, and an operator approval prompt for creating an in-memory review ticket. No real orders are changed.

The final study compares two configurations of Gemini 3.1 Flash-Lite across 15 matched scenarios. A returns the agent draft. B uses the same agent and adds one model call to review the draft against the store policy and tool results before returning the answer.

## Run the experiment

Python 3.9 or later is required. The script uses the Python standard library. For the Gemini backend, provide a Gemini API key at the hidden terminal prompt or through the GEMINI_API_KEY environment variable.

```bash
python demo.py --backend gemini --model gemini-3.1-flash-lite --case all --version agent
python demo.py --backend gemini --model gemini-3.1-flash-lite --case all --version agent --reflect
```

To run a single case, replace `--case all` with a case ID such as `--case T13`. Use the same approval decisions for both configurations. Approve the mock requests in T03, T04, T09, and T15 by entering `YES`. Deny the review request in T13 by entering `NO`. Record a judgment and a short reason after each case. The script writes the results to `runs/`.

## Recorded results

- [Test cases](experiment/test_cases.csv)
- [Configuration A run](experiment/A.jsonl)
- [Configuration B run](experiment/B.jsonl)

The recorded full runs had 11 passes and four partial passes in each configuration. Both produced three unsupported follow-up promises. A made 28 model calls, and B made 43. Each configuration made 13 tool calls.

The two run files preserve the original records. In B, the reason entered for T02 mistakenly repeats the return-window reason from T01. T02 retained its Pass grade. The answer correctly states that order 1001 was shipped and gives tracking number DEMO-001. The report documents this correction.

The repository copy combines the distributed prototype code with the exact T13–T15 case inputs recovered from the recorded runs.
