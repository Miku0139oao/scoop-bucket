# go-agent Scoop bucket

Scoop manifests for [go-agent](https://github.com/Miku0139oao/go-agent).

## Install

```powershell
scoop bucket add go-agent https://github.com/Miku0139oao/scoop-bucket
scoop install go-agent
```

## Status

The first go-agent release has not been published yet. `bucket/go-agent.json`
therefore carries a `0.0.0` placeholder version and a zero SHA-256 hash, while
`checkver` and `autoupdate` are already wired to the release assets and to
`checksums.txt`.

Once `v0.1.0` is tagged, refresh the manifest (for example with
`scoop checkver go-agent -u`, which reads the GitHub release and takes the
hash from `checksums.txt`) and commit it. `scoop install go-agent` then works.
