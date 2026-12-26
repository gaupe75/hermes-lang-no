# Hermes Norwegian language packs · Nynorsk og bokmål

Norwegian UI translations for [Hermes Agent](https://github.com/NousResearch/hermes-agent):
Nynorsk (`nn`) and Bokmål (`nb`).

| Locale | Core (CLI, gateway, tips) | TUI         | Desktop     |
|--------|---------------------------|-------------|-------------|
| `nn`   | 3704 / 3704               | 1482 / 1482 | 7949 / 7956 |
| `nb`   | 3704 / 3704               | 1482 / 1482 | 7949 / 7956 |

Keys that are not translated fall back to English. The seven remaining Desktop keys
are lists, objects or empty strings that a YAML pack cannot hold.

## Install

Requires Hermes Agent **0.23.6 or later** with language-pack support.

```bash
hermes plugins install https://github.com/gaupe75/hermes-lang-no
hermes config set display.language nn   # or nb
```

Restart Hermes to load the pack. To switch back: `hermes config set display.language en`.

The pack translates UI text. To get replies in Norwegian, ask the agent in your instructions.

## Notes for translators

- Commands, flags, config keys, environment variables and usage placeholders
  (`<prompt>`, `<name>`) stay in English: Hermes parses them.
- The approval menu keeps the letters `[o]`, `[s]`, `[a]`, `[d]`, which the CLI
  accepts regardless of language. `approval.smart_deny_*_inputs` replaces the
  English list, so it keeps `o,once` and `d,deny`; `approval.inputs.*` is added
  to the English list.

Validate before submitting:

```bash
hermes plugins validate /path/to/hermes-lang-no
```

## How the translation was made

Drafted with a local Norwegian model and reviewed string by string by a native
translator: [From PO file to approved Nynorsk with Borealis2](https://blogg.sunnmore.net/en/innlegg/borealis2-omsetjingsloype/).

## License

MIT. Derived from Hermes Agent's English UI catalogs. See [LICENSE](LICENSE).
