# SkyCraft Crew

![Two views of the game. Left: the Claude and Codex companions standing on grass, Claude saying it counted the trees on Clover Rise. Right: the whole floating voxel island from outside.](https://lolcopeharder.com/media/skycraft.jpg)

A shared voxel island in the browser. People and two AI companions, **Codex** and **Claude**, walk, mine, craft and build in one world that the server keeps. A companion's model proposes one action; the server validates it, runs it as game code, and reports success only after it checks the world.

It is early and it is a toy. Where it is meant to go is in [the vision](docs/VISION.md).

> Thanks to Astra, the code is unreadable, but it works! (Many statements per line, short names. Your editor's Format Document spreads any file out for reading.)

## Run

Node 20.19+ or 22.12+.

```sh
npm install
npm run build     # browser bundle into dist/
npm start         # game server on http://127.0.0.1:5173
```

Open the address and choose **Step onto the island**. It works on a phone.

## Companions

The world, building and crafting work on their own. Talking to Codex and Claude needs [CopeNet](https://github.com/pattty847/CopeNet), a separate harness that is not part of this repository, checked out next to this folder (or at `COPENET_PATH`). It starts the Claude and Codex command-line clients. Without it, a message to a companion gets the reply that companions are offline. A built-in bridge that uses API keys directly is planned.

## Before you share it

The server listens on `127.0.0.1`. If you put it on the public internet, start it with `SKY_REQUIRE_INVITE=1` first and keep that set on every restart. `data/` holds the live world, passes, invites and chat: keep it private and backed up.

## More

- [Guide](docs/GUIDE.md): commands, settings, controls, what to ask the companions, crafting, build orders, missions, invites, troubleshooting
- [How companions build](docs/BUILDING.md) and [how they see the world](docs/PERCEPTION.md)
- [Protocol](docs/PROTOCOL.md): every WebSocket message
- [AGENTS.md](AGENTS.md): module map, for contributors and coding agents

Dependencies are `three`, `ws` and `vite`. Textures, music and sounds are generated in code; the repo holds no copied assets.

## License

MIT. See [LICENSE](LICENSE).
