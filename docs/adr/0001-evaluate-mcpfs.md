# 0001: Evaluate mcpfs for MCP tools and skills

## Status

Proposed

## Date

2027-01-01

## Context

This is a research lead, not a decision, and it is kept apart from `DECISIONS.md` for that reason.

In a post dated 2026-12-31, Suraj Sharma (`suraj_sharma14`) describes mcpfs as newly open-sourced by OpenAI. The post claims that it mounts MCP servers as Unix filesystems, so agents stop spending context on tool schemas. Tools become commands, resources become files and skills become directories, with no change to the MCP protocol.

The post links no repository. `openai/mcpfs` (Apache-2.0, Rust) matches the description. Its README sets limits that matter here:

- it is a developer demo and is not production ready;
- it should only be used with MCP servers you trust;
- mounts are read-only and need Linux FUSE, or a Linux guest over virtio-fs.

The context-saving claim comes from the post and has not been verified here.

**No MCP configuration was found in this repo's Markdown, shell or Python files**, so there is no existing part that mcpfs would replace. The nearest parts are `install.sh`, which installs this pack, and `skills/zero-state-context/SKILL.md`.

## Decision

Proposal: evaluate mcpfs on one Linux machine with one trusted MCP server. Do not add it to this pack.

If the evaluation goes well, a later proposal could touch `install.sh` (an optional mount step) and `skills/zero-state-context/SKILL.md` (how an agent finds mounted tools). Both would be new behavior, not a change to something that exists.

No rule, skill, script or dependency changes with this record.

## Consequences

- **Expected benefit:** less context spent on tool schemas, and tools that agents can search with ordinary shell commands.
- **Risk:** the project calls itself a demo. Mounting a server processes its catalog at once, and mounted tools run as shell commands, so an untrusted server becomes a larger threat. Machines without Linux FUSE are left out.
- **To measure before accepting:**
  - tokens used at session start and per task, with the same server connected normally and through mcpfs;
  - task success rate and number of wrong tool calls in both setups;
  - what happens when the server is slow, fails or returns misleading text;
  - how credentials for the server are stored and who can read the mount;
  - which team machines can run it.

## Sources

- Post: https://x.com/suraj_sharma14/status/2138523044268384261
- Repository that matches the post: https://github.com/openai/mcpfs
