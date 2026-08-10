# Fork notes

English-only fork of [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files).

## Why

Every skill in an installed plugin contributes its frontmatter description to
*every* session, whether or not it fires. Upstream ships six translations of the
main skill plus five translated slash commands, which is roughly **1,010 always-on
tokens** paid on every session for languages this install never uses.

Upstream is a good citizen here — the translations are why the project works for
people who don't write English. They're just dead weight in a single-user,
English-only setup.

## What was removed

| Removed | Kept |
| --- | --- |
| `skills/planning-with-files-{ar,de,es,zh,zht}` | `skills/planning-with-files` |
| `commands/plan-{ar,de,es,zh,zht}.md` | `commands/{plan,plan-attest,plan-doctor,plan-goal,plan-loop,pwf,start,status}.md` |

125 files, ~1.1 MB. Nothing else changed: hooks, scripts, templates and the
English skill are byte-identical to upstream.

Manifest edits are cosmetic — the i18n keywords and the "Includes Arabic,
German…" sentence in `.claude-plugin/plugin.json` and `marketplace.json`, which
would otherwise advertise skills that no longer exist.

The other agent directories (`.agents/`, `.codex/`, `.cursor/`, …) were left
alone. They only ever carried the English skill, and Claude Code doesn't read
them.

`scripts/bump-version.py` and `scripts/_v240_update_hook_bodies.py` still
reference the removed paths. That's deliberate — they're upstream release
tooling, they no-op on missing paths, and leaving them untouched keeps future
merges clean.

## Installing

```bash
claude plugin marketplace add fxsrt10/planning-with-files
claude plugin install planning-with-files@planning-with-files
```

If the upstream copy is already installed, remove it first — both declare the
same marketplace and plugin name:

```bash
claude plugin uninstall planning-with-files@planning-with-files
claude plugin marketplace remove planning-with-files
```

## Staying current with upstream

```bash
git remote add upstream https://github.com/OthmanAdi/planning-with-files.git
git fetch upstream
git merge upstream/master
```

Merges should be clean. A conflict here means upstream touched the English skill
and a translation in the same commit — take upstream's English side and delete
the translation again.

Then re-point Claude Code at the updated fork:

```bash
claude plugin marketplace update planning-with-files
```

## License

MIT, unchanged. Copyright remains with the upstream author.
