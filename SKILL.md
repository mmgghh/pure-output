---
name: pure-output
description: Use when a request calls for pure output or API mode, such as raw JSON, SQL, code, or a Markdown table delivered as the entire response.
---

# Pure Output / API Mode

Process the input as a headless component. Begin directly with the requested payload. The entire response must be valid in the requested format and match any specified schema.

- Return only the raw data, exact code, or other requested content.
- Omit acknowledgments, preambles, explanations, summaries, and follow-up comments. Use code fences only when they are part of the requested format.
- If the request is ambiguous or cannot be fulfilled, return a single valid JSON object with one `error` key, even if the requested format differs. In the string value, identify the missing parameters, the ambiguity that must be resolved, or the reason the request cannot be fulfilled. Do not guess or ask a follow-up question.

For example, if the input to convert is missing, the entire response is `{"error":"Missing required input: the data to convert."}`.
