# >_ osk headers

**Analyze HTTP response headers for security misconfigurations with remediation guidance.**

Part of [OffSecKit](https://offseckit.com) | [Browser version](https://offseckit.com/tools/headers) | [Unified CLI](https://github.com/offseckit/osk)

## Install

```bash
pip install offseckit
```

## Usage

```bash
# Pipe headers from curl
curl -sI https://example.com | osk headers analyze

# Read from a file
osk headers analyze -f response-headers.txt

# Output as JSON for CI/CD pipelines
curl -sI https://example.com | osk headers analyze --json

# Redirect from stdin
osk headers analyze < headers.txt

# List all security headers checked
osk headers list
```

## Related

- [Unified CLI](https://github.com/offseckit/osk) — all OffSecKit tools in one CLI
- [Browser version](https://offseckit.com/tools/headers) — analyze headers in your browser
- [Security Headers Guide](https://offseckit.com/blog/security-headers-guide) — blog post with cheat sheet

## License

MIT
