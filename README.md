# Game Development Cycle

A resource-only CompozyOS extension that packages a portable team of specialist agents and a task orchestration Loop for game development. The resources intentionally omit fixed runtime providers and models, so each installation inherits the operator's configured defaults.

Requires CompozyOS `0.3.0-beta.17` or newer.

## Included agents

| Agent | Responsibility |
| --- | --- |
| `game_designer` | Gameplay systems, rules, progression, balance, and acceptance criteria. |
| `narrative_designer` | Narrative structure, characters, dialogue, choices, and continuity. |
| `level_designer` | Playable space, topology, routes, gates, encounters, and spatial pacing. |
| `gameplay_engineer` | Technical feasibility and implementation of gameplay behavior. |
| `ux_ui_designer` | Interaction flows, controls, interfaces, feedback, and accessibility. |
| `audio_designer` | Music, ambience, sound effects, cues, mix, and audio integration contracts. |
| `game-qa-engineer` | Functional and technical test coverage, findings, and evidence-backed verdicts. |
| `playtest-designer` | Human playtest hypotheses, scenarios, observations, and retest scope. |

## Included Loops

| Loop | Responsibility |
| --- | --- |
| `orchestrate-game-dev-tasks` | Conducts authored `.compozy/tasks/<slug>` task files in dependency order with one bounded worker session per task and completion proven from task frontmatter. |

The Loop uses `general` as its default conductor. It creates one bounded worker session per pending or in-progress task, waits for each worker in dependency order, and accepts `status: completed` in task frontmatter as the completion proof.

## Install

Install the published GitHub release:

```bash
compozy extension install \
  github:edneyreis999/game-development-cycle@v0.1.0 \
  --allow-unverified
```

Inspect the package and enable it:

```bash
compozy extension preview game-development-cycle -o json
compozy extension enable game-development-cycle
```

The extension publishes its agents and Loops to the global catalog while enabled. Preview before enabling to detect an existing resource with the same name.

## Use an agent

Start a local session with one of the included agents:

```bash
compozy session new --agent game_designer
```

The extension does not require Compozy Network. When collaboration across Live sessions is desired, opt in when creating the session:

```bash
compozy session new \
  --agent gameplay_engineer \
  --network live \
  --network-channel-strategy named \
  --network-channel game-development
```

Network availability and operator policy still apply. Enabling this extension by itself never enrolls a session into Live participation.

## Run the task orchestration Loop

Pass the directory name under `.compozy/tasks/<slug>`:

```bash
compozy loop run \
  --workspace /path/to/game-project \
  --name orchestrate-game-dev-tasks \
  --input 'slug=my-game-feature'
```

Use `--dry-run` first to inspect the resolved agent, input, graph, and runtime without creating a run.

## Develop

Build and validate the resource-only extension:

```bash
compozy extension build . -o json
compozy extension validate ./dist/gen-<hash> -o json
```

Link it to the current workspace during development:

```bash
compozy extension dev . --watch
```

## License

MIT
