# Embed Security

A security-by-design agent skill for AI-assisted software development.

## Features

- Identify project-specific security requirements and trust boundaries before coding.
- Review existing code for weaknesses and propose prioritized fixes without changing code unless requested.
- Verify positive and negative security cases and report evidence and limitations.
- Cover web, filesystem, mutable permissions and AI agent/tool boundaries.

## Install

Clone this repository into a skill directory supported by your coding agent. For Codex, a user-level location is `~/.agents/skills/embed-security`:

```sh
git clone https://github.com/omarsuri/embed-security.git ~/.agents/skills/embed-security
```

## Usage

- `Use $embed-security to review this repository for security weaknesses and suggest prioritized fixes.`
- `Use $embed-security to implement this feature and verify its security requirements.`

See [SKILL.md](SKILL.md) for the workflow, [references](references/) for detailed guidance, and [assets](assets/) for report templates.

## Limitations

This is an instructional skill, not a standalone scanner or mandatory security boundary. Its effectiveness depends on the host agent, available tools and independent verification. Passing tests do not establish that an application is secure. Evaluation artifacts are not included in this initial source publication.
