# MCP Factory

MCP Factory connects Claude Desktop to your own API (from a Swagger / OpenAPI file, a Postman collection or cURL commands), to a Microsoft SQL Server database or to other MCP servers. It can also open forms, dashboards and reports on your data inside the chat. It is a single program with no installer, and you don't need Python.

## Download

Get the file for your computer from the [latest release](https://github.com/eValidation/integrations/releases/latest), under **Assets**:

| Computer | File |
| --- | --- |
| Windows PC (64-bit) | `mcp-factory-windows-x64.exe` |
| Mac with Apple silicon (M1 or newer) | `mcp-factory-macos-arm64.tar` (or `.tar.gz`) |

Intel Macs are not supported. You also need [Claude Desktop](https://claude.ai/download).

## First start

The programs are not code-signed, so your computer warns you the first time. Only continue if you downloaded the file from this page.

**Windows:** put the file in a folder where it can stay, then double-click it. If you see "Windows protected your PC", click **More info**, then **Run anyway**.

**Mac:** put the file in a folder where it can stay, then open Terminal in that folder and run:

```
tar -xf mcp-factory-macos-arm64.tar*
xattr -d com.apple.quarantine mcp-factory
./mcp-factory
```

If your browser already unpacked the file, skip the first line. If `xattr` says "No such xattr", carry on. If macOS still blocks it, open **System Settings > Privacy & Security** and click **Open Anyway**.

The setup window then opens. Press **F1** in it for the quick start and the full user guide.

## Updating from Personal MCP

MCP Factory is the new name of Personal MCP. Put `mcp-factory` in the same folder as the old program, open it once, then restart Claude Desktop. Your configs and licence key carry on as they are, and you can delete the old file.

## Licence

Free to try until 28 February 2027. After that you need a licence key.
