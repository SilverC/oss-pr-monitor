# oss-pr-monitor
GitHub action to immediately close PRs by external contributors that attempt to modify sensitive files.

## Development

Use Node.js 24 (the exact build version is pinned in `.node-version`). The action
also runs on GitHub's Node.js 24 runtime.

```sh
npm ci
npm run lint
npm test -- --runInBand
npm audit
npm run build
```

The build bundles `src/index.js` directly with ncc. Commit the generated
`dist/index.js` whenever runtime dependencies or source code change; CI verifies
that it matches the locked dependency graph.

The scoped `glob` and `minimatch` overrides keep Jest's test discovery and coverage
dependencies on patched releases while their parent packages still request older
major versions. Remove these overrides once the upstream ranges accept the
patched versions, and rerun the full test, coverage, and bundle checks.


Dependabot opens npm security fixes. Plan major toolkit and Babel migrations
with their required code and tooling changes. GitHub Actions updates continue
weekly, and CI audits the complete locked dependency graph on each change.
