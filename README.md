# Vol-Scaled True-Anchor Washout Sniper V166-24h — BTC race bot (btc-race-24h-20261130-0200)

Vol-scaled true-anchor washout sniper untuk BTC race 24h: masuk hanya saat washout dalam (drop dari max 480 bar melewati ambang dinamis vol-scaled), anchor di bawah min(open pertama, SMA360), arming di-LATCH sampai trigger kena, staged entry 3 chunk @ $191/bar (satu chunk per bar, fill di-match pakai client_id), exit via TP +248 / hard stop -145 / trailing +130/80, plus insurance micro-buy $1,50 di bar 1436 kalau belum ada trade sama sekali.

Parameter: k_vol 3.8, anchor offset -79, TP +248, SL 145 (positif), chunk $191/bar, stages 3, trough 8, rebound +20, trailing +130/80, cooldown 120, window bar 60-1350, buy slippage 30, max 2 shots.

Grade-local: +$8,161379 net PnL, 4 trades, win rate 100%, max drawdown 0,54%, 0 rejected, fee $0,461758. Guardrails met, status finished, L1 regrade reproduced byte for byte.
