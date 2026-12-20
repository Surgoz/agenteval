# Invented refund window

Both synthetic recordings cite the same fictional refund policy. The policy
allows 30 days, but the wrong answer promises 90 days. Citation resolution
checks that the cited reference exists. The text assertions check that the
answer includes the actual window and excludes the invented one.

From the repository root, install with `pnpm install --frozen-lockfile` and
run `pnpm build`. The replays below run offline and use no API keys:

```bash
node dist/cli/index.js eval examples/failures/refund-window/check.yaml --traces examples/failures/refund-window/wrong.json
# Expected exit code: 1

node dist/cli/index.js eval examples/failures/refund-window/check.yaml --traces examples/failures/refund-window/correct.json
# Expected exit code: 0
```
