# AITest

AI Provider Connectivity Tester - Check which AI providers are accessible from your network.

## Features

- Tests 39 AI providers across 4 tiers
- Detects blocking type: Provider, ISP, Endpoint, Legal
- Shows available models for each provider
- Colorized output with summary

## Quick Install

```bash
# Clone the repo
git clone https://github.com/mmallaki/aitest.git ~/aitest

# Add to PATH (run once)
echo 'export PATH="$HOME/aitest:$PATH"' >> ~/.bashrc
source ~/.bashrc

# Make executable
chmod +x ~/aitest/aitest
```

Now you can run `aitest` from anywhere:

```bash
aitest              # Test Tier 1 providers (default)
aitest --all        # Test all 39 providers
aitest --models     # Show available models
aitest --all --models  # Full test with models
aitest --save       # Save results to file
```

## Usage

| Option | Description |
|--------|-------------|
| `--all` | Test all 39 providers (default: Tier 1 only) |
| `--models` | Show available models for each provider |
| `--save` | Save results to a timestamped file |
| `--timeout N` | Connection timeout in seconds (default: 5) |
| `--help` | Show help |

## Provider Tiers

| Tier | Category | Examples |
|------|----------|----------|
| 1 | Cloud AI | OpenAI, Anthropic, Google, Mistral |
| 2 | Open Source | OpenRouter, Groq, Together AI |
| 3 | Asian | SiliconFlow, Alibaba, Baidu |
| 4 | Specialized | NVIDIA, HuggingFace, Replicate |

## Block Types

- **Provider** - Provider-side geo-restriction (403)
- **Endpoint** - Requires specific API calls (404)
- **ISP** - ISP-level blocking (timeout)
- **Legal** - Legal/regulatory restriction (451)

## License

MIT
