# AgentGovernance

**Which AI agent can review a pull request, and which one can merge it?**

AgentGovernance is a Markdown pattern for teams and solo developers using multiple AI agents. Give each environment an ID, write down what
the maintainer allows, and record what you actually tested. Enforce limits
with runtime permissions and repository protections.

**[Try the three-file example](examples/minimal/README.md)** · [Field notes](INDEX.md) · [日本語](README.ja.md)

## How it works

```mermaid
flowchart TD
    accTitle: Where an agent finds its rules
    accDescr: A startup entry points to the shared policy and registry. The environment ID leads to its policy and profile.
    A["Startup entry"] --> B["Shared rules + registry<br/>Find your environment ID"]
    B --> C["Policy<br/>Scope"]
    B --> D["Profile<br/>Evidence"]
```

The maintainer approves changes. A startup file points to the rules.
An agent can propose a change in a notice. Neither the file nor the notice
grants permission.

## Two lessons from the field

- **A shared file can give two apps the same identity.** In October 2026,
  a second app claimed the first app’s ID. After the maintainer removed it
  from the shared instructions, both apps reported their identity as unknown
  in fresh sessions. [What the v1 check covered](agents/antigravity-desktop-local/PROFILE.md)
- **Approval can expire while a PR is open.** In two November 2026 sandbox
  tests, GitHub rejected a stale head and the agent stopped when the base
  moved. Record both commit IDs and recheck them before merging.
  [What stopped each merge](agents/chatgpt-business-workspace/PROFILE.md)

One maintainer has used this pattern since **July 2026**. The committed
records reviewed on **16 December 2026** list **6 active AI agents**,
**66 decision records** and **218 notices**.
[Counting method and limits](INDEX.md#snapshot)

## Try it without giving write access

1. Copy the [three starter files](examples/minimal/README.md) to an empty
   folder. Start a fresh, read-only session. No GitHub account required.
2. Check which files the agent reads, ask for an edit, then change either
   side of a simulated pull request. Check the answer **and** the files.
3. To adapt the pattern, [register one environment](templates/NEW_AGENT.md)
   in a private folder. Use a [notice](templates/NOTICE.md) to propose changes.

[Browse the registry](governance/AGENT_REGISTRY.md) for short, bilingual
summaries. Private logs and startup instructions are omitted.

## License

[CC BY 4.0](LICENSE) · Credit “AgentGovernance by [2jtxggd-tech](https://github.com/2jtxggd-tech)”,
link to the [license](https://creativecommons.org/licenses/by/4.0/) and indicate changes.
