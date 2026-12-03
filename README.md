# Pure Output

A Codex skill for returning raw JSON, SQL, code, or other requested content without conversational text. If a request is ambiguous or cannot be fulfilled, the skill returns a single JSON object with an `error` key.

## Install from GitHub

Paste this into Codex.

```text
$skill-installer Install the skill from https://github.com/mmgghh/pure-output using repository path "." and install name "pure-output".
```

The installer needs read access to the private GitHub repository.

## Use the skill

```text
$pure-output Return a JSON object with "status" set to "ok".
```

The response is `{"status":"ok"}`.

If you ask the skill to convert a customer list to CSV without supplying the list, the response is a JSON error such as `{"error":"Missing required input: the customer list to convert."}`.
