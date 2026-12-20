# termaxa Scoop bucket

```
scoop bucket add termaxa https://github.com/termaxa/scoop-bucket
scoop install termaxa
```

Installs the prebuilt Windows binary from [GitHub Releases](https://github.com/termaxa/termaxa/releases), pinned by sha256. The hash in `bucket/termaxa.json` is computed from the downloaded release asset for every version, never copied; Scoop checks it again on your machine before installing.

Termaxa is a Rust hook that stops destructive commands like rm -rf, git reset --hard and DROP TABLE before AI coding agents run them. When one does run, it backs up the files first, so you can undo it. Docs and threat model: https://github.com/termaxa/termaxa

To update: `scoop update termaxa`.
