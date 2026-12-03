![AZOWL Agent by BlueTeamK. Local tools. Explicit permissions.](https://raw.githubusercontent.com/BlueteamK-kor/azwol-agent/8b89ed46e9a5e28283da76a6c1acb57217629d5d/docs/assets/azowl-agent.png)

# AZOWL Agent

Run tasks on your own PC or server with tools you choose. A local profile controls which tools each task can call. Every run gets an ID you can use to look up the result and the permission decision.

## Run your first task

With Git and Node.js 20 or later installed, run the bundled example directly from source.

```sh
git clone https://github.com/BlueteamK-kor/azwol-agent.git
cd azwol-agent
node standalone/agent.cjs run --sample order
```

The built-in `order.total` tool totals the [sample order](standalone/samples/order.json). The output includes `"result": 3000`, `"status": "completed"`, and an `id` for this run.

## Give an agent read-only access

The [document tools](examples/documents/tools.cjs) can read and edit a [maintenance notice](examples/documents/notice.txt). Run the two tasks below from the repository root. Both load the same tools and the same [read-only profile](examples/documents/read-only.json).

```sh
node standalone/agent.cjs run examples/documents/read.json --tools examples/documents/tools.cjs --profile examples/documents/read-only.json
node standalone/agent.cjs run examples/documents/update.json --tools examples/documents/tools.cjs --profile examples/documents/read-only.json
```

| Task | Result | `policy.reason` |
| --- | --- | --- |
| Read the notice (`document.read`) | `completed` · Returns the Friday 3 p.m. notice. | `in_allowlist` |
| Move maintenance to 4 p.m. (`document.update`) | `blocked` · Exits with code `1` before calling the update function. | `explicitly_blocked` |

## Connect your own tool

Save this CommonJS module as `tools.cjs`. Each function takes the task’s `input` and returns a JSON-serializable value. Async functions work too.

```js
module.exports = {
  'report.countRows'(input) {
    return { rows: input.rows.length };
  },
};
```

Save the task and its permission profile in the same directory.

| File | Contents |
| --- | --- |
| `task.json` | `{"tool":"report.countRows","input":{"rows":["A","B"]}}` |
| `profile.json` | `{"allowedTools":["report.countRows"]}` |

```sh
node standalone/agent.cjs run task.json --tools ./tools.cjs --profile ./profile.json
```

The result is `{"rows":2}`. The CLI loads the module with your operating system account’s permissions, so use modules you wrote or reviewed. The profile determines which registered functions a task can call.

## Inspect a run by ID

Replace `TASK_ID` with the `id` from a run and execute this command in the same working directory.

```sh
node standalone/agent.cjs show TASK_ID
```

The CLI returns the original record from `.azowl/task-history.jsonl`. Records include the profile filename (`policy.profile`), the SHA-256 hash of the profile used (`policy.sha256`), and the decision (`allow` or `deny`). Records written by version 0.6.59 remain readable with their original fields.

An explicit block takes precedence over an allowance. A tool missing from `allowedTools` receives `not_in_allowlist`. An allowed tool with no registered function receives `not_registered`. If an allowed function throws, the task status is `failed`.

The `run` command exits with `0` on completion, `1` for a blocked task, a failed run, or a history write failure, and `2` for invalid usage or input files.

## Build and install

The CLI runs directly from JavaScript source. To test it and install the same code as a command on another machine, build a local package.

```sh
npm test
npm run build
npm install --global ./azwol-agent-0.7.0.tgz
azwol-agent run --sample order
```

Copy `azwol-agent-0.7.0.tgz` to the destination before running the install command there. The destination also needs Node.js 20 or later. Tests and packaging run locally without external dependencies, accounts, or API keys.

## Using the agent with a team

The enterprise edition adds organization enrollment in the Windows desktop app and central task assignment through AZOWL AgentOps. Operators can follow a task from its assigned agent to its permission decision, result, and supporting evidence. [AZOWL AgentOps documentation](https://blueteamk.com/docs/agentops/)

## License

The standalone CLI and bundled local core are distributed under the [Apache License 2.0](LICENSE). Attribution and change notices for code adapted from the desktop edition are in the [desktop notice](licenses/desktop/NOTICE) and the [local core notice](local-core/NOTICE).
