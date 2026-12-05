# Pure Output for Codex: Raw JSON, SQL, and Code

Pure Output is a Codex skill for payload-only replies. Use it when you want to paste a query into an editor, copy a Markdown table, or pass JSON or CSV to a script.

The skill asks Codex to return only the requested content and omit prose and code fences unless the requested format calls for them. If required information is missing or the request cannot be fulfilled, the skill calls for a JSON object with a single `error` field. [SKILL.md](SKILL.md) contains the full instructions.

## Install

Paste this into Codex:

```text
$skill-installer Install the skill from https://github.com/mmgghh/pure-output using repository path "." and install name "pure-output".
```

For manual installation:

```sh
mkdir -p ~/.agents/skills
git clone https://github.com/mmgghh/pure-output.git ~/.agents/skills/pure-output
```

## Quick start

```text
$pure-output Return a JSON object with "status" set to "ok".
```

Expected reply: `{"status":"ok"}`.

```text
$pure-output Write a SQL query that counts rows in the orders table.
```

Expected reply: `SELECT COUNT(*) FROM orders;`.

If you request a CSV conversion without providing the data, an example reply is `{"error":"Missing required input: the data to convert."}`. Validate generated payloads before using them in automated workflows.
