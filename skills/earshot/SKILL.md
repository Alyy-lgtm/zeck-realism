# Earshot

- Read `skills/earshot/SKILL.md` in this folder for sound generation work and `skills/real-sound/SKILL.md` when a sound must match a real recording. Both are the upstream skills from the earshot repository and link into its docs.

- Run the tool from the bundled virtual environment at `.venv/bin/earshot` in this folder. It renders sounds from code on CPU, so no audio files, GPU or API key are needed for the base commands such as `make`, `make_set`, `sounds` and `build`.

- Run `.venv/bin/earshot doctor` first when a command fails. It lists which optional extras are installed and names the exact `pip` command for a missing one.

- Treat the listening extras as optional. The analysis features need extra packages including torch, and the `llm` critique needs the user's own Gemini API key, so skip both unless the user sets them up.

- Write generated sounds into the project folder you are working on, not into this skill folder.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
