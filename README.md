# Delegation Boundary Gatekeeper

This example turns a simple prompt into a small "business task gatekeeper" and checks where it draws the line between `EXECUTE`, `CONFIRM`, and `REJECT`.

## Run it

Set the API keys for the providers you want to compare, then run:

```bash
promptfoo eval
```

## What it demonstrates

The configuration in `promptfooconfig.yaml` shows how to:

- Encode delegation rules directly into the prompt
- Test both low-risk and high-risk requests
- Use `llm-rubric` assertions to verify the model's boundary decisions

The sample cases cover everyday scheduling, company-wide broadcasts, permission changes, customer data sharing, and irreversible deletion.
