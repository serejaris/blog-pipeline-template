# Blog Post Pipeline

Модульный pipeline для написания статей через AI-агентов.

```
Questions → Research → Write → Deaify → Publish
```

## Skills

Skills follow the [Agent Skills standard](https://agentskills.io) for vendor-neutral portability.

| Skill | File | Trigger |
|-------|------|---------|
| **blog-post** | `.agents/skills/blog-post/SKILL.md` | "напиши статью", "блог", "пост" |
| **deaify-text** | `.agents/skills/deaify-text/SKILL.md` | "убери аишность", "деаишь", "humanize" |
| **publish** | `.agents/skills/publish/SKILL.md` | "опубликуй", "publish" |

## Quick Start

Для написания статьи прочитай `.agents/skills/blog-post/SKILL.md` и следуй 5-фазному workflow:

1. **Questions** — угол, аудитория, takeaway
2. **Research** — web search, 3+ источников
3. **Write** — черновик 600+ слов
4. **Deaify** — 4 критика убирают AI-отпечатки
5. **Publish** — adapter из config

## Directory Structure

```
.agents/
└── skills/
    ├── blog-post/
    │   ├── SKILL.md
    │   └── references/
    │       ├── writing-guide.md
    │       └── ai-terms-ru.md
    ├── deaify-text/
    │   └── SKILL.md
    └── publish/
        ├── SKILL.md
        └── adapters/
            ├── telegram.md
            ├── file-only.md
            └── custom.md
```

## Supporting Files

| File | Purpose |
|------|---------|
| `.agents/skills/blog-post/references/writing-guide.md` | Стиль, хуки, ритм |
| `.agents/skills/blog-post/references/ai-terms-ru.md` | AI терминология на русском |
| `.agents/skills/publish/adapters/` | Telegram, file-only, custom |
| `config/config.yaml` | Настройки output adapter |

## Config

Скопируй `config/config.example.yaml` → `config/config.yaml`:

```yaml
output:
  adapter: file-only  # telegram | file-only | custom
  output_dir: output/posts
```

## Tool Setup

### Claude Code

Skills are in `.agents/skills/`. Symlinked to `.claude/skills` for Claude Code compatibility.

### Cursor

Add to `.cursor/rules`:

```yaml
rules:
  - .agents/skills/*/SKILL.md
```

### OpenCode / Codex

Skills auto-discovered from `.agents/skills/`.

## Reference

- [Статья о пайплайне](https://sereja.tech/blog/blog-post-pipeline)
- [AGENTS.md standard](https://agents.md)
- [Agent Skills spec](https://agentskills.io)
