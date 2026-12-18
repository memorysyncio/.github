<p align="center">
  <a href="https://memorysync.io">
    <img src="https://raw.githubusercontent.com/memorysyncio/.github/main/profile/banner.png" alt="MemorySync: the memory infrastructure layer for production AI" width="640">
  </a>
</p>

<p align="center">
  <b>Long-term memory for AI agents and apps.</b><br>
  MemorySync remembers what each person tells your AI and brings it back the next time they talk, in every session, tool and agent.
</p>

<p align="center">
  <a href="https://memorysync.io">Website</a> ·
  <a href="https://docs.memorysync.io">Docs</a> ·
  <a href="https://docs.memorysync.io/quickstart">Quickstart</a> ·
  <a href="https://status.memorysync.io">Status</a> ·
  <a href="https://x.com/memorysyncio">X</a>
</p>

<p align="center">
  <a href="https://pypi.org/project/memorysync/"><img src="https://img.shields.io/pypi/v/memorysync?label=pypi&color=black" alt="PyPI version"></a>
  <a href="https://www.npmjs.com/package/memorysync-sdk"><img src="https://img.shields.io/npm/v/memorysync-sdk?label=npm&color=black" alt="npm version"></a>
</p>

```python
from memorysync import MemorySyncClient  # pip install memorysync

ms = MemorySyncClient(api_key="YOUR_API_KEY", base_url="https://api.memorysync.io",
                      end_user_id="user_42")
ms.add("Prefers short answers and dark mode.")
print([m.text for m in ms.query("how should I reply?", k=3).memories])
```

The memory engine runs as a managed service. The plugins, adapters, examples and benchmarks below are open source.

- **Plugins:** [memorysync-plugins](https://github.com/memorysyncio/memorysync-plugins) for Claude Code, Cursor and other coding agents · [memorysync-cursor-starter](https://github.com/memorysyncio/memorysync-cursor-starter), a Cursor project template
- **Adapters:** [n8n-nodes-memorysync](https://github.com/memorysyncio/n8n-nodes-memorysync) · [memorysync-dify](https://github.com/memorysyncio/memorysync-dify) · [memorysync-pipecat](https://github.com/memorysyncio/memorysync-pipecat)
- **Examples:** [memorysync-first-memory](https://github.com/memorysyncio/memorysync-first-memory), your first memory in Python, TypeScript, JavaScript or cURL · [livekit-memorysync-example](https://github.com/memorysyncio/livekit-memorysync-example), a voice agent that remembers callers
- **Benchmarks:** [memory-benchmarks](https://github.com/memorysyncio/memory-benchmarks), retrieval latency you can measure yourself with one script

More than 50 integrations, from LangChain and CrewAI to Mastra and the Vercel AI SDK, are listed at [memorysync.io/integrations](https://memorysync.io/integrations).
