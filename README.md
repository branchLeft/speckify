# speckify

Speckify turns an OpenAPI description of a web service into versioned TypeScript and Python packages, choosing the version number from what actually changed. PublicPress, branchLeft's platform for independent journalism, uses it to keep its own services' interfaces in step.

In a repository that holds an OpenAPI document, `npx speckify init --owner your-github-org` sets it up; [using speckify](docs/usage.md) covers the rest.

## Run and test

Use the Node version in `.nvmrc` and pnpm.

```sh
pnpm install
pnpm lint
pnpm typecheck
pnpm format
pnpm test
pnpm build
```

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report a security problem privately, as the [security policy](https://github.com/branchLeft/.github/blob/main/SECURITY.md) describes; do not open a public issue.

[MIT](LICENSE). The two files from oasdiff in `data/` are under the Apache License 2.0; see [data/README.md](data/README.md).
