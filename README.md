# Skemia

A working map of a Salesforce org, built from its source. See how everything connects, what a change will break, who can access what, and ship cleaner permissions, all from your own machine. The analysis is source-only and never connects to an org.

This repository hosts the downloadable app. Grab the build for your operating system from the [latest release](https://github.com/ialameh/skemia/releases/latest).

## Download

| Operating system | File |
|---|---|
| macOS, Apple silicon | `skemia-macos-arm64` |
| macOS, Intel | `skemia-macos-x64` |
| Linux (x64) | `skemia-linux-x64` |
| Windows (x64) | `skemia-win-x64.exe` |

## Run

macOS and Linux:

```
chmod +x skemia-macos-arm64
./skemia-macos-arm64 serve
```

Windows:

```
skemia-win-x64.exe serve
```

It prints a local URL (for example http://127.0.0.1:4999). Open it in your browser, then scan a Salesforce DX project, upload a metadata zip, or open an existing map.

## First-run warning

These builds are not code-signed yet, so your operating system shows a warning the first time you run them.

- macOS: right-click the file, choose Open, then Open again. Or clear the quarantine flag: `xattr -d com.apple.quarantine skemia-macos-arm64`.
- Windows: on the SmartScreen prompt, choose More info, then Run anyway.

## Requirements

The analysis runs fully local and offline. Org actions (retrieve, harvest, deploy, pull assignments) use your own Salesforce CLI, so install and authenticate `sf` if you want those. Nothing leaves your machine otherwise.

## Verify your download

Each release includes `SHA256SUMS.txt`.

```
sha256sum -c SHA256SUMS.txt        # Linux
shasum -a 256 -c SHA256SUMS.txt    # macOS
```

## License

Skemia is a licensed application. The binary runs a read-only trial; licensed features unlock with a key. Copyright Issam Alameh. All rights reserved.
