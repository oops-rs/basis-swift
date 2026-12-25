# basis-swift

[basis](https://github.com/oops-rs/basis), the embeddable agent harness, as a Swift package.
The harness runs in your app's process on macOS and iOS: no `basis` binary and no subprocess.
Your approver and your event view are ordinary Swift.

```swift
.package(url: "https://github.com/oops-rs/basis-swift", from: "0.2.0")
```

Swift 6.4 or later; macOS 13, iOS 16.

## Use

```swift
import Basis

let workspace = try await Workspace.open(
    path: repoURL.path,
    options: WorkspaceOptions(provider: .anthropic, apiKey: key, history: .directory(path: historyDir))
)

let run = try workspace.prepare()
let report = try await run.send("what does this repo do?") { event in
    if let text = event.assistantText { print(text, terminator: "") }
}
print(report.outcome, report.usage.totalTokens)

// Same conversation: the model sees everything said so far.
try await run.send("and which part is riskiest?")
```

Every `WorkspaceOptions` field is optional. basis reads no `config.json` unless you name one
with `configFile`.

### Approving tool calls

Without an approver every call is allowed. With one, each consequential call waits for your
answer, and an approver that throws denies:

```swift
try await run.send("bump the deps", approve: { request in
    request.sideEffectLevel == .localState ? .allow : .deny("this app allows local edits only")
})
```

A denial's reason is what the model reads as the call's result, so say what it should do next.
With both closures, the observer is the trailing closure and `approve:` follows it:

```swift
try await run.send("bump the deps") { event in
    print(event.type)
} approve: { request in
    request.sideEffectLevel == .localState ? .allow : .deny("this app allows local edits only")
}
```

### Stopping

```swift
let control = TurnControl()
stopButton.action = { control.stop() }    // end at the next round, keep the work
cancelButton.action = { control.cancel() } // abandon the turn and roll it back
try await run.send(prompt, control: control)
```

### Events

`onEvent` receives every event of the turn, in order, on a basis thread. Hop to your own actor
before touching UI. Each `Event` is one line of basis's
[JSONL stream](https://github.com/oops-rs/basis/blob/main/docs/embedding.md): `type` names it,
and `decode(_:)` reads the fields you need into your own `Decodable`.

### Host tools

A `HostTool` is a tool your app implements. `replacesBuiltin: true` puts it in place of basis's
own tool of that name, such as `shell`, which basis otherwise refuses to shadow. The turn waits
for `call`; cancelling the turn stops waiting, and what the call already did stays done.

```swift
let workspace = try await Workspace.open(
    path: root.path,
    options: WorkspaceOptions(
        provider: .openAi, model: "gpt-5.5", modelIsResolved: true, apiKey: key,
        systemPrompt: persona, discovery: false, toolRoster: ["shell"], fileTools: false
    ),
    tools: [MyShell()]
)
let run = try workspace.prepare(options: ConversationOptions(effort: .high, responsesReplayOnly: true))
try await run.send(prompt, limits: TurnLimits(toolBudget: 64, deadlineSeconds: 300))
```

### Serving your own tasks over A2A

`A2aServer` is basis-a2a's server over tasks your app runs. Implement `A2aTaskHost` (start,
standing, cancel, settled, reply, artifacts, and progress pulled by cursor) and, for anything
but loopback, an `A2aAuthenticator`. The server mints each task's id and hands it to `start`,
serves both A2A bindings, the card, per-principal scoping and streams, and after a restart awaits
unsettled tasks again rather than starting them. Attributes your authenticator returns reach
`start` beside the principal's name.

```swift
let server = try await A2aServer.serve(
    options: A2aServeOptions(name: "librarian", description: "Answers from its catalog.",
                             stateDir: stateDir.path, address: "0.0.0.0:8080"),
    host: Librarian(), authenticator: GatewayTokens()
)
// ...
await server.shutdown()
```

A host may persist and publish a new descriptive identity without restarting tasks:

```swift
try server.updateIdentity(name: "librarian", description: "Answers from an expanded catalog.",
                          version: "2", skills: learnedSkills)
```

Subsequent public and extended cards see one consistent snapshot. Authentication,
endpoints and protocol capabilities still come from the running service. The host
owns authorization and persistence; no remote mutation method is added. Updating
a stopped server fails. `shutdown()` releases its service state so the same state
directory can be reopened while the old Swift object is still in scope.

### Resuming

`run.agentId()` names the conversation. `workspace.resume(agentId:)` picks it up later, from the
same workspace's history.

## Developing

You need Rust 1.95 or later with the Apple targets
(`rustup target add aarch64-apple-darwin x86_64-apple-darwin aarch64-apple-ios aarch64-apple-ios-sim x86_64-apple-ios`)
and Xcode.

```sh
PLATFORMS=macos scripts/build-xcframework.sh   # Rust → build/BasisFFI.xcframework + generated Swift
swift test
```

`scripts/release.sh <version>` builds every slice and prepares the release. The decisions behind
the package are in [`docs/adr/`](docs/adr/).

## License

MIT. The bindings are generated by [UniFFI](https://github.com/mozilla/uniffi-rs) (MPL-2.0).

### Reasoning summaries

`ConversationOptions(effort: .high, reasoningSummary: .auto)` requests both effort
and provider-generated summary text. Summary may also be `.concise` or `.detailed`,
or omitted to preserve the provider default; it is independent of effort.
`conversationOptions()` reads the saved choice, including on resume. Support and
whether any summary is emitted belong to the provider. Existing `setEffort` mirrors
basis's compatibility setter and clears a configured summary.

### Code Mode

`ConversationOptions(codeMode: true)` offers basis's JavaScript `code` tool to a
prepared run, and `codeScriptTimeSeconds` replaces the 120-second script-time limit.
An explicit `toolRoster` must include `"code"` beside the tools scripts compose.
Pass `ResumeOptions(codeMode: true, toolRoster: ...)` to `workspace.resume(agentId:options:)`
to offer `code` (and restate the roster) on a resumed run.
