## Git Push Troubleshooting

Make sure to `git push` outside the container, as you won't be able to `git push` inside the container due to permission issue.

## Committing Tips

If you aren't allowed to commit, try the following:

1. Make sure you are using a [conventional commit message](https://www.conventionalcommits.org/en/v1.0.0/).
2. Run `bun run check` and try to fix the errors.
3. If you believe the errors are not related to your code changes, try syncing with
   - `git pull`
   - `bun run secrets:pull all all`
   - `bun run sync`

## Syncpack Troubleshooting

If you see errors about `syncpack`, try the following:

```zsh
$ syncpack format && syncpack fix
✗ Node.js/npx/tsx process failed with stderr: error: Cannot find module './cjs/index.cjs' from ''

Bun v1.3.2 (Linux arm64)

error: script "syncpack:fix" exited with code 1
```

Try `bun install` **outside** the dev container and then try again inside the dev container.
