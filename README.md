# fm-access-pcc

A TypeScript library for Apple's `fm serve` on macOS. It exposes the `system` (on-device) and `pcc` (Private Cloud Compute) models through a programmatic API.

**Why Terminal?** In this project's testing, PCC was available when `fm serve` ran in the foreground in macOS Terminal, but not when launched in several other contexts. This package can start `fm serve --socket` in Terminal and communicate with it over a Unix-domain socket, so your application can use the models without itself running inside Terminal. PCC availability still depends on your Mac, macOS configuration, and Apple's service.

```text
Your application
            |
    fm-access-pcc library
            |  HTTP over a Unix socket
            v
Terminal.app: fm serve --socket
            |
       system / pcc
```

Generation, streaming, chat, and model discovery use `fm serve` only. The package also exposes quota usage and token counting through separate `fm` CLI commands; it does not wrap every `fm` capability.

## Requirements

- macOS 27+ with `/usr/bin/fm` and the desired models available.
- Bun 1.0 or later for development commands.
- A graphical macOS session with Terminal available for automatic startup. macOS may request Automation permission to control Terminal.
- For PCC, keep the foreground Terminal session running. A healthy socket alone does not guarantee PCC is available; check model availability.

## Install

The latest released archive is v1.0.0. It predates the library-only changes described here and still includes the bundled server:

```bash
bun add https://github.com/tariqwest/fm-access-pcc/releases/download/v1.0.0/fm-access-pcc-1.0.0.tgz
```

For local development, clone the repository and run `bun install` and `bun run build`.

## How it works

When a generation or discovery request needs a server, the library checks the configured socket. If it is not healthy and auto-start is enabled, it:

1. Writes a launcher at `~/.config/fm-access-pcc/start-fm-serve.command` by default.
2. Opens the launcher in Terminal using AppleScript, falling back to `open -a Terminal`.
3. Waits for `fm serve` health on the Unix socket, then sends requests through it.

An already-running server at the configured socket is reused. Concurrent startup requests for the same socket are coalesced within one process, but separate processes are not coordinated.

For PCC, leave the Terminal window running. In testing, `nohup` and redirected streams kept the process alive after closing Terminal, but PCC was unavailable even before the window was closed. This package does not use direct `fm respond`, PTY-backed `fm chat`, or a separate Lab bridge as fallbacks.

### Start or share a socket manually

Run this in Terminal.app:

```bash
mkdir -p ~/.config/fm-access-pcc
fm serve --socket ~/.config/fm-access-pcc/fm.sock
```

Set `FM_ACCESS_PCC_SERVE_SOCK` to use a different or shared socket. Set `FM_ACCESS_PCC_AUTO_SERVE=0` to disable automatic Terminal launches. Errors from `fm serve` are returned to the caller; when the server is unavailable, discovery reports the models as unavailable.

## Library

```typescript
import {
  respond,
  createChatSession,
  getAvailableModels,
  getQuotaUsage,
  countTokens,
} from 'fm-access-pcc';

// Check actual availability before using PCC.
const models = await getAvailableModels();
const pcc = models.find((model) => model.model === 'pcc');
if (!pcc?.available) {
  throw new Error(`PCC is unavailable: ${pcc?.reason ?? 'model not found'}`);
}

const result = await respond('Explain Swift concurrency briefly.', {
  model: pcc.model,
  instructions: 'Be concise.',
});
console.log(result.text, result.backend); // backend: 'fm-serve'

for await (const chunk of respond('Explain async/await.', {
  model: 'system',
  stream: true,
})) {
  process.stdout.write(chunk.text);
}

const chat = await createChatSession({ model: pcc.model });
console.log(await chat.send('What is Swift?'));
console.log(await chat.send('How does it handle concurrency?'));
await chat.close();

console.log(await getQuotaUsage(pcc.model));
console.log(await countTokens('Hello world')); // system model only
```

`respond()` accepts `model`, `instructions`, `stream`, and `history`, plus an optional library-only `AbortSignal` as `signal`. The default model is `pcc`. Chat sessions retain conversation history in memory; closing a session discards it. `getAvailableModels(model?)` returns model availability and its source. `getQuotaUsage(model?)` and `countTokens(prompt, options?)` call the standalone CLI; token counting supports `instructions`, `image`, and `transcript` options.

The library export also includes `ensureFmServe`, socket and health helpers, transport functions, and Zod schemas and TypeScript types. See `src/index.ts` for the complete export list.

## Configuration

| Variable | Purpose |
| --- | --- |
| `FM_ACCESS_PCC_SERVE_SOCK` | Socket path; default `~/.config/fm-access-pcc/fm.sock` |
| `FM_ACCESS_PCC_AUTO_SERVE` | Auto-launch Terminal by default; set `0` or `false` to disable |
| `FM_ACCESS_PCC_AUTO_SERVE_TIMEOUT_MS` | Health-check wait per launch attempt; default `12000` |
| `FM_ACCESS_PCC_SERVE_LAUNCHER` | Override the generated launcher path |
| `FM_BIN_PATH` / `FM_BIN` | Override the `fm` executable for startup, quota, and token counting |
| `XDG_CONFIG_HOME` | Override the base configuration directory when set |

## Development

```bash
bun install
bun run test
bun run typecheck
bun run build
```

Tests mock the transport and Terminal-launch interactions. For an end-to-end PCC check, run against a real, foreground Terminal-hosted server on a supported Mac.

## Related projects

- [fm-acp](https://github.com/tariqwest/fm-acp) exposes the same Terminal-hosted `fm serve` approach to ACP clients and can share a socket.
- [fm-server](https://github.com/tariqwest/fm-server) provides a higher-level OpenAI-compatible server using this package for PCC.

## License

MIT
