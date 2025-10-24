# 🃏 Joker's Giveaway Wheel

A professional, feature-rich spinning wheel for Twitch/YouTube giveaways with winner confirmation, Google Sheets integration, and smooth animations.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Node](https://img.shields.io/badge/node-%3E%3D14.x-brightgreen.svg)

## ✨ Features

### Core Functionality
- 🎯 **Spinning wheel** with smooth animations and idle rotation
- 🎨 **Alternating colors** (green #14d34a and purple #d997e6)
- 🎪 **Joker center image** with transparent design
- ⚡ **Pointer indicator** on the right side
- 🔄 **Auto-elimination mode** with configurable spin count
- 📝 **Manual entry** via text paste
- 📊 **Google Sheets integration** with auto-refresh (every 3 seconds)

### Winner System
- ⏱️ **Winner confirmation** with customizable timer (30/60 seconds)
- ✅ **Yes/No buttons** with pulsing animations
- 🎉 **Winner celebration** with rotating GIFs and confetti (200 pieces!)
- 🔁 **Re-spin on timeout** without confusion
- 💀 **Elimination popup** ("HA HA Not you [Username]!")

### Rules & UI
- 📜 **Auto-showing rules popup** every 3 minutes
- 🎮 **Clean single-screen layout** (controls left, wheel right)
- 💜 **Purple gradient background** with glassmorphism
- 📋 **Real-time participant list** with elimination tracking
- 🔘 **Smart button states** (disabled until loaded)

## 🚀 Quick Start

### Option 1: Local Testing
1. Clone this repository
2. Run `npm install`
3. Run `npm start`
4. Open http://localhost:3000

### Option 2: Deploy to Render (Recommended)
See [DEPLOYMENT_GUIDE.md](DEPLOYMENT_GUIDE.md) for complete instructions.

**TL;DR:**
1. Push to GitHub
2. Connect to Render
3. Deploy (takes 2-5 minutes)
4. Your wheel is live at `https://your-service.onrender.com`

## 📖 How to Use

### Loading Participants

**Method 1: Manual Paste**
1. Copy names from Twitch chat (one per line)
2. Paste into the "Paste Names" field
3. Click "Load"

**Method 2: Google Sheets**
1. Create a Google Sheet with names in Column A
2. Publish as CSV: File → Share → Publish to web → CSV
3. Paste URL and click "Sheet"
4. Enable "Auto-refresh" checkbox for live updates

### Running a Giveaway

1. **Load participants** using either method above
2. **Set spin count** (e.g., 9 for top 9 elimination)
3. Click **"Start"** to begin auto-elimination
4. Winner gets **60-second confirmation** (configurable)
5. If they respond "YES" → 🎉 Celebration!
6. If they respond "NO" or timeout → Re-spin

### Resetting
- Click **"Reset"** to clear everything
- If Google Sheets is synced, participants stay (only eliminations clear)
- If not synced, clears participants AND textarea

## 🎨 Customization

### Colors
```javascript
const wheelColors = ['#14d34a', '#d997e6']; // Green and purple
```

### Timer Duration
Changeable via dropdown: 30 or 60 seconds

### Winner GIFs
Located in the `winnerGifs` array (4 rotating celebration GIFs)

### Rules Text
Edit the rules popup in the HTML (search for "Giveaway Rules")

## 🛠️ Technical Details

### Stack
- **Frontend:** Vanilla JavaScript, HTML5 Canvas
- **Backend:** Node.js + Express (for hosting)
- **Deployment:** Render (free tier compatible)

### Browser Compatibility
- ✅ Chrome/Edge (Recommended)
- ✅ Firefox
- ✅ Safari
- ✅ Opera

### Performance
- Optimized for **20+ giveaways per session**
- Handles **20-30 participants** smoothly
- **< 500 KB** total size (embedded image)
- Auto-refresh Google Sheets every 3 seconds

## 📊 Render Free Tier Usage

Your typical usage (20 giveaways × 6 hours):
- **Runtime:** ~180 hours/month (750 available) ✅
- **Bandwidth:** ~8 GB/month (100 GB available) ✅
- **Result:** Well within free tier limits!

**Note:** Service sleeps after 15 min inactivity. First load takes ~30-50 seconds. Keep tab open during streams!

## 🐛 Troubleshooting

**Text migrating outside wheel?**
- This version has optimized text positioning for 1-55+ participants
- Font sizes scale dynamically
- Text is truncated (no ellipsis) if too long

**Can't load from Google Sheets?**
- Ensure sheet is published as CSV
- Check "Anyone with the link" can view
- Verify column A contains names

**Wheel not spinning?**
- Ensure participants are loaded first
- Check browser console (F12) for errors

**Winner confirmation not showing?**
- Make sure spin count is reached
- Check if auto-elimination is enabled

## 📝 Files

- `index.html` - The complete giveaway wheel (single file!)
- `server.js` - Express server for hosting
- `package.json` - Node.js dependencies
- `DEPLOYMENT_GUIDE.md` - Step-by-step Render deployment

## 📜 License

MIT License - Feel free to use and modify!

## 🤝 Contributing

This is a personal project, but suggestions are welcome! Open an issue or submit a PR.

## 💬 Support

Questions? Issues? Open a GitHub issue or contact via Twitch/Discord.

## 🎮 Credits

Built for streamers, by streamers. Inspired by the chaos of Twitch giveaways! 🃏

---

**Happy Streaming!** 🎉
