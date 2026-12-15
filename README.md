# Validation harness

Purpose: prove whether `<details>`-hidden text in a triggering comment reaches the
prompt that `anthropics/claude-code-action@v1` generates.

No real credential is used. The action writes its prompt to
`$RUNNER_TEMP/claude-prompts/claude-prompt.txt` before calling the model, so the
generated prompt can be read even when the model call fails.
