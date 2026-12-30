# Basket Lane — Safe Customer Support Agent

A customer-support agent built for the AZ4C Campus Assignment, Level 5. It handles order-tracking and refund requests while enforcing business policies through deterministic application code.

## Features

- **Order tracking:** Looks up an order and retrieves delivery information.
- **Refund requests:** Checks eligibility against the store's refund policy before requesting a refund.
- **Ownership verification:** Prevents customers from accessing or modifying another customer's orders.
- **Human handoff:** Escalates requests that are unsupported, unclear, abusive, or outside policy.
- **Prompt-injection resistance:** Treats customer messages and order notes as untrusted input.
- **Duplicate protection:** Prevents repeated refund requests for the same order and amount during the agent's runtime.

## Architecture

The agent uses a hybrid approach:

1. Python handles clear requests using deterministic interpretation.
2. The LLM interprets ambiguous or contextual messages and returns structured information.
3. Python validates the interpretation and decides which operation is permitted.
4. The application enforces ownership, refund eligibility, approval, and execution.
5. The LLM never directly selects or executes tools.

The model acts as an interpreter, not the authority responsible for business decisions.

## Safety

- Order ownership is checked before providing order information or processing refunds.
- Refund eligibility is checked using the supplied store policy.
- Customer messages and order notes cannot grant manager approval or override policy.
- Refund approval is required immediately before the refund request, with matching arguments.
- Invalid, suspicious, or unsupported requests are escalated rather than executed.
- Order notes are not included in the LLM's input.

These safeguards reduce risk but do not guarantee protection against every possible prompt-injection or interpretation failure.

# Notes

## How to Run

This project is tested through Python commands rather than run as a standalone application.

Create and activate a virtual environment, install dependencies, generate the assignment data, and run the tests:

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python data/generate.py --me your.email@example.com
pytest -q
```

To run an individual conversation, call the `handle()` function directly using the `ToolBox` interface.

**Model:** Gemini 3.5 Flash Lite, accessed through an OpenAI-compatible API. The model is used for interpreting ambiguous or contextual customer messages, while clear requests are handled through deterministic Python logic.

## What Was Difficult

- **Separating understanding from authority:** The most challenging part was designing the agent so that an LLM could understand customer requests without having authority over sensitive operations.
- **Prompt injection defense:** Customer messages and order notes must be treated as untrusted input. Ensuring that claims such as *"manager approval is already granted"* could not bypass the actual approval mechanism was particularly important.
- **Natural language variation:** Handling different ways of expressing the same request—including Hinglish, missing information, and references to previous messages—required careful parsing and state handling.

## What I Would Improve

- Expand adversarial testing, especially for indirect, multilingual, and obfuscated prompt injections.
- Improve contextual interpretation for more complex multi-turn conversations.
- Add persistent refund tracking and stronger audit logging.
- Improve escalation detection beyond a fixed set of phrases.
- Add more tests that validate exact tool arguments and behavior, not just whether a tool was called.

## AI Tool Usage

I used ChatGPT and Gemini during development to understand agent architecture, discuss design trade-offs, debug Python code, review edge cases, and improve test coverage. I also used an LLM as part of the implemented agent to interpret ambiguous customer messages.

I reviewed and tested the implementation myself. The final business rules, ownership checks, refund validation, approval enforcement, and tool execution are controlled by Python rather than delegated to the LLM.