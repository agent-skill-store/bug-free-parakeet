> **Join our developer community!**
> 💬 [Telegram](https://t.me/TokensFlowapi)
> 🎮 [Discord](https://discord.gg/qEWRY6jyt)
> 🌐 [Website](https://tokensflow.net)

# TokensFlow

**Unified AI API Gateway for indie developers. One API Key to access GPT-5, Claude 3.5, DeepSeek, Qwen, and more.**

## Features

- **Unified Interface**: One API Key for all major models.
- **OpenAI Compatible**: Directly replace your existing OpenAI codebase without any changes.
- **Pay-as-you-go**: Pay via PayPal, top up, and use instantly.
- **Instant Delivery**: API Key sent to your email automatically upon successful payment.

## Quick Start (Get running in 2 minutes)

1. Visit [https://tokensflow.net](https://tokensflow.net) to complete payment.
2. Check your email for the API Key.
3. Start making requests using the endpoint below.

```bash
curl https://tokensflow.net/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -d '{
    "model": "deepseek-ai/DeepSeek-V4-Flash",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
