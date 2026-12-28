# Lecture 6 Answers (第6回 解答)

## Exercise (演習)

- STEP 1, tool name: `glossary_search_glossary`
- STEP 2, [tool call]: `glossary_search_glossary({'query': '3レベル'})`
- STEP 3, [tool call]: `fetch_fetch({'url': 'https://modelcontextprotocol.io/'})` (then `glossary_search_glossary({'query': 'Model Context Protocol'})` was also called)
- STEP 4, [tool call]: `aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング 概要'})`, then `aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})`
- What I noticed:
  - Editing only the config file took the agent from 1 tool to 7. I did not change the agent's code.
  - Input tokens went from 709 in STEP 2 to 10,403 in STEP 3 and 11,300 in STEP 4. The questions were different, so this is not an exact comparison, but the descriptions of all 7 tools and the long text the tools returned probably both added to it.
  - In STEP 4, the model searched in Japanese first, then searched again in English.
  - The page returned by fetch contained instructions written for AI agents (`agent: instructions:`). Outside text goes straight to the model, so it is important to check that a page can be trusted.

## Homework (宿題)

- Level: **Implementation (実装)**
- What I did:
  - Added `make_quiz(lecture)`, my tool from Lecture 3, to `app/tools.py`, with its description and messages rewritten in English.
  - Published it in `app/mcp_server.py` with `server.tool()(tools.make_quiz)`. I did not change the agent's code.
  - If a lecture has no glossary terms, the tool returns a clear message that lists the lectures that do.
- Result:
  - `glossary_make_quiz` appeared in the tool list, and `uv run pytest -q` gave 28 passed.
  - "Create a quiz for Lecture 2." (`gemini-3.5-flash-lite`) called `glossary_make_quiz({'lecture': 2})`. The model asked what "PEFT" means and did not reveal the answer.
  - "Create a quiz for Lecture 99." called `glossary_make_quiz({'lecture': 99})`. I ran this one on `gemini-3.1-flash-lite` because the default model kept returning 503 errors.
  - The trace showed: `[tool return] glossary_make_quiz -> There are no glossary terms for Lecture 99. Lectures with terms: 1, 2, 3, 4, 6`
  - The model then said it could not make a quiz for Lecture 99 and offered one for the available lectures.
- What I noticed:
  - The message arrived as a normal `[tool return]`, not a `[tool error]`. Because it listed the valid lectures, the model could suggest what to do next.
  - The model changed the meaning a little. My tool said there are no glossary terms for Lecture 99, but the model said the lecture "does not exist". For Lecture 5, which exists but has no terms, that would be wrong, so the wording of a tool's message matters.
  - The model kept the answer hidden, as the tool description asked, so the description can also affect how the model behaves.