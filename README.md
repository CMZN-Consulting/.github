# CMZN Consulting on GitHub

Edit [`profile/README.md`](profile/README.md) to update the [public organization page](https://github.com/CMZN-Consulting). This root README is for maintainers.

## Before opening a pull request

Check project links and confirm that claims about proofs, releases and experiments match the linked sources. Keep personal titles consistent with [A. Arda Uzan’s profile](https://github.com/ardauzan).

From the repository root, install the pinned [shared formatter](https://github.com/CMZN-Consulting/formatter), format tracked files and check the result.

```bash
bun install --frozen-lockfile
bun run format
bun run format:check
```

The [format workflow](.github/workflows/format.yml) runs the check on pushes and pull requests. In VS Code, run the **Format repository** task.

## License

Original writing is available under CC BY 4.0 and repository automation under MIT. [License and attribution](LICENSE.md)
