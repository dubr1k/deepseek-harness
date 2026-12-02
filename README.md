# DeepSeek Harness

English | [中文](README.zh.md)

[Русский](README.ru.md)

DeepSeek Harness (`dsh`) is an open-source agent harness developed by [DeepSeek AI](https://deepseek.com).

It is built on an **everything-is-a-plugin** architecture and powered by [Cordis](https://github.com/cordiverse/cordis), whose design is described in [_A Programming Paradigm for Spatiotemporal Composability_](https://arxiv.org/abs/2608.25512).

Documentation: [https://deepseek-harness.github.io/deepseek-harness/](https://deepseek-harness.github.io/deepseek-harness/)

## Our macOS build

This fork ships **fork-2026.12.02** for the original signed **DSH Desktop 0.2.2-rc.5** on macOS ARM64. The source tree is based on **Harness 0.2.3-alpha.3**.

The kit includes **Codex 0.3.4-rc.13** with ChatGPT sign-in, GPT-6.2 Astra and Sol, Fast mode, quota display, and in-chat image creation and editing. It also includes native agent roles, Workspace tools, Project Passport, Task templates, Firecrawl MCP integration, and the DSH adapter for Graphify **0.9.124**. Describe the desired aspect ratio in the prompt and use the transparent-background option when needed. The gallery shows actual dimensions. Right-click an image and choose **Save as…** to save the original in Desktop.

Download the [fork Desktop DMG for Apple Silicon](https://github.com/dubr1k/deepseek-harness/releases/tag/fork-v0.2.3-alpha.3). Follow the [Desktop kit installation guide in Russian](local-distribution/README.ru.md). See the [pinned component versions](local-distribution/versions.json), [kit checksums](local-distribution/SHA256SUMS), and [verification results](local-distribution/evidence/build-2026.12.02.json).

## Developer preview

DeepSeek Harness is in _developer preview_ and iterating rapidly. **THERE WILL BE COMPATIBILITY-BREAKING CHANGES.**

Review the [safety notice](SAFETY.md) before running the project.

## Run

### Run from `npm`

Install `Node.js`, then run:

```sh
npx @deepseek-ai/dsh web
```

The command starts the Web UI at `http://127.0.0.1:3080` by default and opens it in the default browser for a local launch. An SSH launch only prints the host URL because the SSH client or editor owns the local forwarded address. Pass `--no-open` to run the server without opening a browser. See [Web UI guide](docs/user/guide/index.md).

### Run from source

To run from a repository checkout:

```sh
git clone https://github.com/deepseek-ai/deepseek-harness.git
cd deepseek-harness
pnpm install
pnpm run build
pnpm dsh web
```

`pnpm run build` prepares the repository artifacts. `pnpm dsh web` uses those built artifacts without rebuilding.

## Community and support

- Submit feedback or bug reports through [GitHub Discussions](https://github.com/deepseek-ai/deepseek-harness/discussions).
- Add the [`dsh-plugin`](https://github.com/topics/dsh-plugin) topic to your plugin repository for discoverability.
- Join <a href="https://discord.gg/4MrtZUhpxg">DeepSeek Harness Discord community</a>.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md).

## Development

Start with the [development guide](docs/development.md) and [architecture documentation](docs/architecture.md).

`pnpm run dev:web` builds, serves, and rebuilds client bundles on source edits in one terminal, and `make help` lists the matching Make targets for Web and Desktop; the guide's application commands section owns the full table.

For agents, follow [AGENTS.md](AGENTS.md).

## Citation

```bibtex
@misc{deepseek-harness2026,
  title={DeepSeek Harness: Everything is a Plugin},
  author={DeepSeek-AI},
  year={2026},
  publisher={GitHub},
  howpublished={\url{https://github.com/deepseek-ai/deepseek-harness}},
}
```

## License

[MIT](LICENSE)

Third-party dependencies and their licenses are disclosed in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
