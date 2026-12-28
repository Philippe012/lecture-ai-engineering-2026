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

- Level:
- What I did:
- Result:
- What I noticed: