## Git Push Troubleshooting

Make sure to `git push` outside the container, as you won't be able to `git push` inside the container due to permission issue.

## Committing Tips

If you aren't allowed to commit, try the following:

1. Make sure you are using a [conventional commit message](https://www.conventionalcommits.org/en/v1.0.0/).
2. Run `bun run check` and try to fix the errors.
3. Try running `bun install` and `bun run check` again.