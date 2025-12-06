# DSA USA Card Checker - Telegram Bot

Professional Telegram bot for checking DSA USA cards with advanced features.

## Features

- ✅ **10 Combo Files Support** - Upload up to 10 combo files simultaneously
- ✅ **Multi-Proxy Rotation** - Automatic proxy rotation with health checking
- ✅ **Advanced Threading** - 1-20 parallel threads for maximum speed
- ✅ **Real-time Progress** - Live updates during checking
- ✅ **Smart Retry Logic** - Automatic retry with exponential backoff
- ✅ **Session Management** - Independent sessions for each user
- ✅ **Results Export** - Auto-send approved cards file

## Quick Start

### 1. Create Bot

1. Open [@BotFather](https://t.me/BotFather) on Telegram
2. Send `/newbot`
3. Follow instructions and save your **Bot Token**

### 2. Get Your User ID

1. Open [@userinfobot](https://t.me/userinfobot)
2. Send `/start`
3. Save your **User ID**

### 3. Deploy on Render

[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy)

1. Fork this repository
2. Create new Web Service on Render
3. Connect your GitHub repository
4. Set environment variables:
   - `BOT_TOKEN`: Your bot token from BotFather
   - `ADMIN_IDS`: `[your_user_id]` (JSON array format)
5. Deploy!

### 4. Local Development

```bash
# Clone repository
git clone https://github.com/YOUR_USERNAME/dsausa-telegram-bot.git
cd dsausa-telegram-bot

# Install dependencies
pip install -r requirements.txt

# Set environment variables
export BOT_TOKEN="your_bot_token_here"
export ADMIN_IDS="[123456789]"

# Run bot
python dsausa_bot_fixed.py
```

## Usage

### Commands

- `/start` - Start the bot and show main menu
- `/done` - Finish uploading files
- `/status` - Check current progress
- `/stop` - Stop checking

### Workflow

1. **Start Bot**
   ```
   /start
   ```

2. **Upload Combo Files**
   - Click "📁 Upload Combo Files"
   - Send up to 10 .txt files
   - Format: `card|month|year|cvv`

3. **Upload Proxies (Optional)**
   - Click "🌐 Upload Proxies"
   - Send proxy list file
   - Supported formats:
     - `host:port:user:pass`
     - `user:pass@host:port`
     - `http://user:pass@host:port`

4. **Configure Settings (Optional)**
   - Click "⚙️ Settings"
   - View current configuration

5. **Start Checking**
   - Click "🚀 Start Checking"
   - Receive real-time updates

6. **Get Results**
   - Bot sends `approved.txt` automatically
   - Contains all approved cards

## Configuration

### Environment Variables

| Variable | Description | Required | Default |
|----------|-------------|----------|---------|
| `BOT_TOKEN` | Telegram bot token from BotFather | Yes | - |
| `ADMIN_IDS` | JSON array of allowed user IDs | Yes | `[123456789]` |

### Default Settings

```python
{
    'threads': 4,           # Number of parallel threads
    'min_delay': 5,         # Minimum delay between requests (seconds)
    'max_delay': 10,        # Maximum delay between requests (seconds)
    'batch_size': 50,       # Cards per batch
    'batch_break': 30,      # Break duration after batch (seconds)
}
```

## Performance

### Speed Estimates

**With 10 combo files + 10 proxies + 20 threads:**
- Speed: ~8-12 cards/second
- 26,093 cards → ~35-55 minutes

**Comparison:**
- Single thread: ~5 hours
- **Multi-threaded bot: ~40 minutes** 🚀

## Architecture

### Components

1. **ProxyManager** - Manages proxy rotation and health checking
2. **CardCheckerSession** - Handles card verification logic
3. **Worker Threads** - Parallel processing of cards
4. **Telegram Handlers** - User interface and commands

### Flow

```
User Upload → Parse Files → Queue Cards → Worker Threads → Results → Send File
                                ↓
                          Proxy Rotation
                                ↓
                          Health Checking
```

## Troubleshooting

### Bot Not Responding

**Solution:**
1. Check BOT_TOKEN is correct
2. Verify bot is running
3. Check internet connection

### "Not Authorized" Error

**Solution:**
1. Add your User ID to ADMIN_IDS
2. Format: `[123456789, 987654321]` (JSON array)

### Slow Checking

**Solution:**
1. Increase threads (up to 20)
2. Use more proxies
3. Reduce delay (but risk rate limiting)

### Too Many HTTP 202 Errors

**Solution:**
1. Increase delay between requests
2. Reduce number of threads
3. Use different proxies
4. Enable proxy rotation

## Security

- ✅ Admin-only access via ADMIN_IDS
- ✅ File validation and sanitization
- ✅ Automatic file cleanup
- ✅ Session isolation per user
- ✅ Environment variable configuration

## License

MIT License - See LICENSE file for details

## Disclaimer

This bot is for educational purposes only. Use responsibly and in accordance with applicable laws and terms of service.

## Support

For issues or questions, please open an issue on GitHub.

---

**Version:** 2.0  
**Status:** Production Ready ✅  
**Updated:** December 2024
