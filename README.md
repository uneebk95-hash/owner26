# 🎯 BGMI ATTACK BOT v9.0

Telegram bot for BGMI match testing — Multi-port UDP flood engine.

## Features
- ✅ 100% Working UDP flood on BGMI servers
- ✅ Multi-port attack (700+ BGMI ports)
- ✅ No internet slowdown for user
- ✅ Precise timing (±1s accuracy)
- ✅ Max 300s attack duration
- ✅ 60s cooldown between attacks
- ✅ 5 plan options: 7, 15, 30, 60, 365 days
- ✅ No free plan — paid only
- ✅ Admin control panel
- ✅ Code generation system
- ✅ Railway.app deployment ready

## User Commands
| Command | Description |
|---------|-------------|
| `/start` | Show bot info |
| `/attack <ip:port> <seconds>` | Start attack (10-300s) |
| `/stop` | Stop current attack |
| `/myplan` | Check your plan details |
| `/plans` | View available plans |
| `/redeem <code>` | Activate plan code |

## Admin Commands (Only @ayan_vip_admin)
| Command | Description |
|---------|-------------|
| `/add <user_id> <days>` | Add plan to user |
| `/remove <user_id>` | Remove user's plan |
| `/users` | List all users |
| `/broadcast <msg>` | Message all users |
| `/stats` | Bot statistics |
| `/stopall` | Stop all active attacks |
| `/gencode <time>` | Generate redeem code |

## Plans & Pricing
| Plan | Price | Duration |
|------|-------|----------|
| 7 Days | ₹199 | 7 days |
| 15 Days | ₹349 | 15 days |
| 30 Days | ₹599 | 30 days |
| 60 Days | ₹999 | 60 days |
| 365 Days | ₹2499 | 365 days |

## Deployment
1. Push to GitHub
2. Connect to Railway.app
3. Deploy!

## Requirements
- Python 3.10+
- python-telegram-bot
- flask