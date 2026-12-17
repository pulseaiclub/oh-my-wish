# Oh My Wish

**A high-quality, curated collection of skills for better software development.**

Oh My Wish is a library of reusable, well-crafted **skills** — modular, drop-in capability packages that help developers build software faster, more consistently, and with higher quality.

## Why

Software development involves countless recurring tasks: scaffolding projects, writing tests, reviewing code, updating documentation, managing releases, and more. Every time a team solves one of these problems from scratch, quality varies and time is wasted.

Oh My Wish collects the best solutions into a single curated repository of skills so that:

- **Quality is consistent** — every skill is reviewed, documented, and maintained.
- **Work is reusable** — solve a problem once, benefit everywhere.
- **Onboarding is faster** — new team members get battle-tested capabilities out of the box.

## What Is a Skill?

A skill is a self-contained package that encapsulates a single capability. It includes:

- A `SKILL.md` manifest (name, description, usage)
- The prompts, scripts, or configuration it needs
- References and examples

Skills are designed to be:

- **Single-purpose** — do one thing well
- **Self-contained** — no hidden dependencies
- **Documented** — clear usage and examples
- **Composable** — combine skills to build larger workflows

## Repository Structure

```
oh-my-wish/
├── README.md              # This file
├── CONTRIBUTING.md        # How to contribute a skill
├── skills/
│   ├── _template/         # Starter template for new skills
│   └── <skill-name>/      # Each skill lives in its own directory
└── LICENSE
```

## Quick Start

```bash
git clone git@github.com:pulseaiclub/oh-my-wish.git
cd oh-my-wish
```

Browse the `skills/` directory, copy a skill into your project, or follow [CONTRIBUTING.md](CONTRIBUTING.md) to add your own.

## Quality Standards

Every skill in this repository must meet these standards:

1. **Clear purpose** — one responsibility, stated up front.
2. **Documentation** — usage, inputs, outputs, and examples.
3. **Reliability** — behaves predictably; edge cases considered.
4. **Maintainability** — readable code, no unnecessary complexity.
5. **License clarity** — this repository is MIT-licensed.

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) before submitting a skill.

## License

[MIT](LICENSE)
