# Personal MCP

Personal MCP connects Claude Desktop to your own API (from a Swagger / OpenAPI file) or to a Microsoft SQL Server database. It is a single program with no installer, and you don't need Python.

## Download

Get the file for your computer from the [latest release](https://github.com/eValidation/integrations/releases/latest), under **Assets**:

| Computer | File |
| --- | --- |
| Windows PC (64-bit) | `personal-mcp-windows-x64.exe` |
| Mac with Apple silicon (M1 or newer) | `personal-mcp-macos-arm64.tar` |

Intel Macs are not supported. You also need [Claude Desktop](https://claude.ai/download).

## First start

The programs are not code-signed, so your computer warns you the first time. Only continue if you downloaded the file from this page.

**Windows:** put the file in a folder where it can stay, then double-click it. If you see "Windows protected your PC", click **More info**, then **Run anyway**.

**Mac:** put the file in a folder where it can stay, then open Terminal in that folder and run:

```
tar -xf personal-mcp-macos-arm64.tar
xattr -d com.apple.quarantine personal-mcp
./personal-mcp
```

If your browser already unpacked the file, skip the first line. If `xattr` says "No such xattr", carry on. If macOS still blocks it, open **System Settings > Privacy & Security** and click **Open Anyway**.

The setup window then opens. Press **F1** in it for the full user guide.

## Licence

Free to try until 28 February 2027. After that you need a licence key.
