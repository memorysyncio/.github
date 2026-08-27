<p align="center">
  <a href="https://memorysync.io">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://memorysync.io/memorysync-logo-white.png">
      <img src="https://memorysync.io/memorysync-logo.png" alt="MemorySync" width="360">
    </picture>
  </a>
</p>

<h3 align="center">The Memory Infrastructure Layer for Production AI</h3>

<p align="center">
  Store, recall, and govern context at scale — with low-latency retrieval,<br>
  multi-tenant isolation, and full audit visibility.
</p>

<p align="center">
  <a href="https://memorysync.io"><img src="https://img.shields.io/badge/website-memorysync.io-6C4FE0" alt="Website"></a>
  <a href="https://docs.memorysync.io"><img src="https://img.shields.io/badge/docs-docs.memorysync.io-6C4FE0" alt="Documentation"></a>
  <a href="https://status.memorysync.io"><img src="https://img.shields.io/badge/status-live-2ea44f" alt="Status"></a>
  <a href="https://pypi.org/project/memorysync/"><img src="https://img.shields.io/pypi/v/memorysync?label=PyPI&color=3775A9&logo=pypi&logoColor=white" alt="PyPI"></a>
  <a href="https://www.npmjs.com/package/memorysync-sdk"><img src="https://img.shields.io/npm/v/memorysync-sdk?label=npm&color=CB3837&logo=npm" alt="npm"></a>
</p>

---

## What is MemorySync?

MemorySync gives AI agents durable, shared memory. One API stores conversations,
facts, and preferences — and recalls the right context in milliseconds, across
every framework, coding agent, and voice platform your team uses.

- **One memory, every surface** — the same memories follow your users across
  Claude Code, Cursor, LangChain, LiveKit, n8n, and 35+ other integrations.
- **Built for production** — multi-tenant isolation, encryption at rest,
  role-based access, audit trails, and usage analytics out of the box.
- **Fast by default** — prefetched recall and low-latency retrieval designed
  to sit inside real-time loops, including voice.

> MemorySync is a **closed-source commercial platform**. The repositories in
> this organization contain our public plugins, client-side integration code,
> and runnable examples.

## Get started in two minutes

```bash
# Python
pip install memorysync

# TypeScript / JavaScript
npm install memorysync-sdk
```

```python
from memorysync import MemorySyncClient

ms = MemorySyncClient(api_key="...", base_url="https://api.memorysync.io")

ms.add("User prefers window seats.")

result = ms.query("seating preference", k=5)
for m in result.memories:
    print(m.id, m.text)
```

**[Create a free account →](https://memorysync.io)** · **[Quickstart guide →](https://docs.memorysync.io)**

## Public repositories

| Repository | Purpose |
| --- | --- |
| [memorysync-plugins](https://github.com/memorysyncio/memorysync-plugins) | Plugins for Claude Code and other agent platforms |
| [memorysync-first-memory](https://github.com/memorysyncio/memorysync-first-memory) | Minimal starter — store and recall your first memory in cURL, Python, and TypeScript |

## Resources

- **Documentation** — [docs.memorysync.io](https://docs.memorysync.io)
- **API reference** — [docs.memorysync.io/api/overview](https://docs.memorysync.io/api/overview)
- **Release notes** — [docs.memorysync.io/release-notes](https://docs.memorysync.io/release-notes)
- **System status** — [status.memorysync.io](https://status.memorysync.io)
- **Support** — [support@memorysync.io](mailto:support@memorysync.io)
- **Security reports** — [security@memorysync.io](mailto:security@memorysync.io) (see our [security policy](https://github.com/memorysyncio/.github/blob/main/SECURITY.md))
