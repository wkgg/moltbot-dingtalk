# moltbot-dingtalk

DingTalk channel plugin for [Moltbot](https://github.com/moltbot/moltbot).

Connect your DingTalk enterprise robot to Moltbot using Stream mode (WebSocket) - **no public domain required**.

## Installation

```bash
moltbot plugins install moltbot-dingtalk
```

## Configuration

After installation, configure your DingTalk bot credentials:

```bash
moltbot channels add dingtalk
```

You will need:
- **App Key** - From your DingTalk enterprise robot
- **App Secret** - From your DingTalk enterprise robot

## Features

- Stream mode connection (WebSocket-based, no public domain needed)
- Support for private chats and group messages
- Automatic message format conversion
- Session webhook support with REST API fallback

## Documentation

For detailed setup instructions, see the [DingTalk channel documentation](https://docs.molt.bot/channels/dingtalk).

## License

MIT
