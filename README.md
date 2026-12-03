# idea-to-spec

A Claude skill that turns a vague product idea or one-line ticket into a spec a coding agent can build from. It confirms who the users are and what they gain, walks the user journey to find where people fall off, maps the decisions the work forces, interviews you on the ones that matter, and checks the finished spec with a fresh reader.

The skill itself is [SKILL.md](SKILL.md).

## Install in Claude Code

Clone straight into your personal skills folder:

```bash
git clone https://github.com/has-n/idea-to-spec.git ~/.claude/skills/idea-to-spec
```

Update later with:

```bash
git -C ~/.claude/skills/idea-to-spec pull
```

## Use

Invoke it with `/idea-to-spec` followed by the idea, or ask Claude to "spec this out".
