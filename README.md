# SpiceManager

SpiceAI runtime configuration that indexes all spec repositories and enables hybrid semantic + keyword search.

## Prerequisites

- [Spice CLI](https://docs.spiceai.org/getting-started/installation) installed
- OpenAI API key (for embeddings)
- GitHub personal access token (for repo access)

## Installation

### 1. Install Spice CLI

```bash
curl https://install.spiceai.org | /bin/bash
```

Verify installation:
```bash
spice version
```

### 2. Configure Environment Variables

```bash
cd SpiceManager
cp .env.example .env
```

Edit `.env` and add your keys:

| Variable | Required | Description |
|----------|----------|-------------|
| `SPICE_OPENAI_API_KEY` | Yes | OpenAI API key for generating embeddings ([get one](https://platform.openai.com/api-keys)) |
| `GITHUB_TOKEN` | Yes | GitHub PAT with `repo` scope ([create one](https://github.com/settings/tokens)) |
| `SPICE_CLOUD_API_KEY` | No | Only needed for Spice Cloud mode |

### 3. Customize Repository URLs (Optional)

If you've forked the spec repositories, update `spicepod.yaml`:

```yaml
datasets:
  - from: github:github.com/YOUR-ORG/YOUR-SecuritySpec/files/main
    name: security_spec
    # ...
```

## Running Spice

### Local Mode (Default)

```bash
cd SpiceManager
spice run
```

This starts the Spice runtime locally and indexes all configured datasets.

### Cloud Mode

Set your Spice Cloud API key and run with the `--cloud` flag:

```bash
export SPICE_CLOUD_API_KEY=your-key
spice run --cloud
```

## Verifying Setup

Once running, test that datasets are indexed:

```bash
# List datasets
spice sql "SHOW TABLES;"

# Test a query
echo "SELECT path, content FROM security_spec LIMIT 1;" | spice sql
```

## Troubleshooting

### "GitHub authentication failed"
- Verify `GITHUB_TOKEN` is set in `.env`
- Ensure token has `repo` scope for private repos
- Check token hasn't expired

### "OpenAI API error"
- Verify `SPICE_OPENAI_API_KEY` is set in `.env`
- Check your OpenAI account has available credits
- For rate limits, wait and retry

### "Dataset not found"
- Wait for initial indexing to complete (may take 1-2 minutes)
- Check `spice run` output for errors
- Verify repository URLs in `spicepod.yaml` are correct

### "Connection refused"
- Ensure `spice run` is running in another terminal
- Default port is 50051 (gRPC) and 8090 (HTTP)

## Resources

- [Spice AI Website](https://spiceai.org)
- [Spice AI Documentation](https://docs.spiceai.org)
- [Spice AI GitHub](https://github.com/spiceai/spiceai)
