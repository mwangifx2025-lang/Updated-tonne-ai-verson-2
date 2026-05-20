# SMC AI Hedge Fund Terminal X PRO

A professional trading dashboard featuring Smart Money Concepts (SMC) analysis with real-time TradingView charts and AI-powered trading signals.

## 🚀 Features

### 📊 Trading Dashboard
- **Real-time TradingView Charts** - Professional charting for 15-minute timeframes
- **Multiple Market Support**
  - Forex: EURUSD, GBPUSD, USDJPY, AUDUSD
  - Crypto: BTCUSDT, ETHUSDT
  - Commodities: XAUUSD (Gold)
- **Technical Indicators** - RSI, MACD, Volume overlays
- **Visual Support/Resistance** - Green support lines and red resistance lines
- **Supply/Demand Zones** - Cyan demand zones and orange supply zones

### 🧠 SMC Analysis Engine
- **Candlestick Patterns** - Engulfing, Hammer, Morning Star, Shooting Star, Evening Star
- **Market Structure** - Breakout of Structure (BOS) and Change of Character (CHOCH)
- **Order Blocks** - Bullish demand and bearish supply zone detection
- **Fair Value Gaps (FVG)** - Gap analysis for entry opportunities
- **Momentum Analysis** - Bullish/bearish momentum detection
- **Multi-Timeframe** - 1M, 5M, 15M, 1H, 4H analysis

### 🎯 Trading Signals
- **Automated Signals** - BUY/SELL/WAIT with confidence scores (up to 94%)
- **Entry & Exit Levels** - Precise entry zones and stop loss levels
- **Signal Confirmation** - Multi-factor confirmation checklist
- **Voice Alerts** - Audio notifications when signals trigger

### 💬 Live Market Feed
- Real-time analysis updates every 25 seconds
- Pattern detection notifications
- Signal confidence metrics

## 📁 Project Structure

```
.
├── index.html      # Main HTML structure
├── styles.css      # Dark theme styling (neon cyan/green/red)
├── script.js       # Analysis engine & logic
└── README.md       # This file
```

## 🛠️ Installation

1. Clone the repository
2. Serve files via HTTP (required for TradingView widget)
3. Open `index.html` in a modern web browser

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx http-server

# Using Live Server (VS Code)
# Install "Live Server" extension and launch
```

## 📖 Usage

1. **Select a Market** - Click on any symbol in the left sidebar
2. **Monitor Analysis** - Review the 9-card analysis grid in real-time
3. **Track Signals** - Watch for BUY/SELL signals in the "AI Decision" card
4. **Check Feed** - See live analysis updates in the right panel
5. **Listen Alerts** - Volume on for voice signal notifications

### Analysis Cards

| Card | Description |
|------|-------------|
| Market Structure | BOS/CHOCH detection |
| Liquidity | Buy/Sell side liquidity status |
| Candle Pattern | Current candlestick pattern |
| Order Block | Demand/Supply zone classification |
| Fair Value Gap | FVG identification |
| Momentum | Momentum direction strength |
| Support & Resistance | Key price levels |
| Multi Timeframe | Multi-TF bias (1M-4H) |
| AI Decision | Final BUY/SELL/WAIT signal |

## ⚠️ Disclaimer

This is an **educational demonstration tool**. It generates simulated market analysis using randomized data patterns. It is **NOT suitable for live trading**. For actual trading:

- Connect real market data APIs
- Implement verified SMC algorithms
- Use proper risk management
- Consult financial advisors
- Paper trade before risking capital

## 🔧 Customization

### Change Analysis Interval
Edit `script.js` line: `setInterval(analyze,25000);`
- Value in milliseconds (25000 = 25 seconds)

### Modify Colors
Edit `styles.css`:
- Support: `#00ff88` (green)
- Resistance: `#ff3b5c` (red)
- Demand: `#00d9ff` (cyan)
- Supply: `#ff9900` (orange)

### Add More Symbols
Add entries to `index.html` sidebar:
```html
<div class="market" onclick="setSymbol('SYMBOL:CODE')">
SYMBOL
</div>
```

## 📱 Responsive Design

- **Desktop (1200px+)** - Full layout with sidebar, chart, analysis, and feed
- **Tablet/Mobile (<1200px)** - Hides right feed panel, adjusts grid to 2 columns

## 🎨 Theme

- **Background**: Dark navy (`#050816`)
- **Panels**: Deep blue (`#09111f`, `#0b1220`)
- **Accent**: Neon cyan (`#00d9ff`)
- **Success**: Neon green (`#00ff88`)
- **Alert**: Hot pink (`#ff3b5c`)

## 🔗 Dependencies

- **TradingView Lightweight Charts** - Professional charting
- **Web Speech API** - Voice notifications
- **Vanilla JavaScript** - No frameworks required

## 📧 Support

For issues or suggestions, open a GitHub issue in the repository.

## 📄 License

MIT License - Feel free to modify and use for educational purposes.

---

**Created for educational purposes. Not financial advice.**
