# AGENTS.md: ipac

IPAC (Integrated Personality as Code): a public write-up and draft specification for
keeping a person's knowledge, voice and working context in version-controlled files that
AI agents can load. Contents are Markdown and a few YAML examples: `IPAC-MANIFESTO.md`,
`spec/`, `examples/`, `ideas/`. Nothing builds or runs here.

## Rules

- This repository is public. Never add a private address, login, personal name or
  handle, internal note, ticket number or date. Say "Imogen Labs" where an author is
  needed.
- There is no build or test suite. Before saying a change is done, reread it and check
  that every link and file name resolves.
- Examples under `examples/` are generic templates, never a real person's data.
- Keep the README links in step with the files in `spec/`, `examples/` and `ideas/`.
- Plain words and American English.

## Branches and pull requests

- One change per branch and pull request, against `main`: `type/KEY-short-slug`, title
  `type: KEY imperative subject`.
- No `Co-Authored-By` lines. Never push to `main` without the owner's yes.

## Read when

| When you are about to...  | Read                 |
|---------------------------|----------------------|
| Change the specification  | spec/file-structure.md |
| Add an open question      | ideas/               |
| Change the argument       | IPAC-MANIFESTO.md    |
