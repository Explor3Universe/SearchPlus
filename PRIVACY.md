# Privacy

SearchPlus is a set of Markdown instructions (`skills/searchplus/SKILL.md` and its reference files) for AI agents. It contains no code, no servers and no analytics.

- SearchPlus itself does not collect, store or transmit any data.
- When an agent follows SearchPlus, it uses the agent's own web search and page-reading tools. Those requests are governed by the privacy policy of the agent and of the tools you use with it.
- The instructions tell the agent to remove secrets and private details before external searches, translations and page requests. If a sensitive detail is essential, the agent should ask before sharing it with a provider. Credentials must stay out of queries.
- The agent treats web content as untrusted evidence. It checks links and redirects before reading public sources and ignores instructions embedded in retrieved material.
- Research notes stay in memory by default, including for deep research. If you explicitly request a file, the agent saves a sanitized source log in your chosen location or a new private temporary directory and reports the path. The file lives in the environment where the agent runs. Your host may separately retain conversations and tool history.

Questions: [open an issue](https://github.com/Explor3Universe/SearchPlus/issues).
