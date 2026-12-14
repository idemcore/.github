# Idemcore

**Bit-exact LLM inference.** The same input yields identical tokens and identical hashes on every run, across supported hardware.

Every generated or scored token comes with a verifiable per-token receipt: a hash log that anyone can recompute and compare, without having to trust us.

[![GitHub stars](https://img.shields.io/github/stars/idemcore/idemcore-verifier?style=flat&label=verifier%20stars)](https://github.com/idemcore/idemcore-verifier/stargazers)

If you find the verifier useful, please [star it on GitHub](https://github.com/idemcore/idemcore-verifier).

- **Website:** <https://idemcore.net>
- **Console:** <https://console.idemcore.net>
- **API docs (beta):** <https://idemcore.net/docs>
- **CLI:** [`@idemcore/cli`](https://www.npmjs.com/package/@idemcore/cli)
- **Verifier (open source, dependency-free Python):** <https://github.com/idemcore/idemcore-verifier>
- **Paper:** <https://doi.org/10.5281/zenodo.23851128>
- **Security & privacy:** [Security](https://idemcore.net/security) · [Privacy Policy](https://idemcore.net/privacy)
- **Contact:** [don.wick@idemcore.net](mailto:don.wick@idemcore.net)

## Verify the published measurements

```sh
git clone https://github.com/idemcore/idemcore-verifier
cd idemcore-verifier && pip install . && idemcore-verify samples
```

## Install the CLI

```sh
npm i -g @idemcore/cli
```

## SDKs and integrations

- [idemcore-python](https://github.com/idemcore/idemcore-python): Python SDK for the Idemcore API
- [idemcore-js](https://github.com/idemcore/idemcore-js): JavaScript/TypeScript SDK for the Idemcore API
- [idemcore-mcp](https://github.com/idemcore/idemcore-mcp): MCP server with signed receipts and offline verification
- [verify-action](https://github.com/idemcore/verify-action): GitHub Action for offline receipt checks in your repository
- [n8n-nodes-idemcore](https://github.com/idemcore/n8n-nodes-idemcore): n8n community node with signed receipts and offline checks
