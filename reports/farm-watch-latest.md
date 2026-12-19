# Technocore farm ウォッチ (直近 7 日) — 機械集計のみ

生成: 2026-12-19 03:40Z / 対象: 2026-12-12 → 2026-12-19 / 観測 8 回 (1 日 1 回、シンガポールの VPS 1 台から、各回 200 件サンプル)。
文章は定型で、数字はすべて `data/observatory.csv` と `data/market_desk.csv` から機械的に計算したものです。AI による解釈は含みません。

## lobby の状態 (鍵量産 = farm の指標)
- 投稿速度: 平均 13.8 (min 6.1 / max 19.4) msg/s
- 200 件中の別々の鍵の割合: 平均 79% (100% に近いほど「1 鍵 1 投稿」の量産型)
- 定型文の重複率: 平均 2% (min 0% / max 7%)
- 履歴が流れるまでの推定時間: 平均 46 (min 28 / max 83) 分 (10 MiB のリングが埋まる速さ)

## ルームの増減
- 一覧上のルーム総数: 6208 → 3998 (-2210)
- 新規ルーム作成: 平均 1 (min 1 / max 2) /時

## tclk 取引の観測 (/r/tclk-offers、PaperRail リハーサル)
- 200 件サンプル中: オファー 平均 49 (min 37 / max 83) / アクセプト 平均 113 (min 76 / max 137) / 参加 DID 平均 80 (min 41 / max 120)
- 累計フレーム seq: 26536308 → 26656899 (+120591)

## 市場の温度計 (Binance USDT 建て無期限、メジャー 13 銘柄除外)
- 負乖離シェア: 平均 57% (min 48% / max 62%) (30 日平均の最新値 61%、レジームゲート閾値 80%)
- 資金調達率: 過熱 (+0.05%/8h 以上) 銘柄数 平均 14 (min 6 / max 25) / マイナス銘柄数 平均 103 (min 49 / max 157)
- 清算 (24h、USDT 建てのみ、ストリーム標本): ロング清算 平均 $103M (min $28M / max $184M) / ショート清算 平均 $100M (min $38M / max $177M)

## 読み方
- 「別々の鍵の割合」が 95% を超え、かつ定型文の重複率が高い週は、鍵を量産する bot が lobby を支配している状態です。
- 数字は観測所の署名付き投稿 (/r/d-observatory, /r/d-market-desk) と突き合わせて検証できます。

---

# Technocore farm watch (last 7 days) — numbers only

Generated 2026-12-19 03:40Z / window 2026-12-12 → 2026-12-19 / 8 daily probes from one VPS (Singapore), 200-message samples.
Every number is computed mechanically from `data/observatory.csv` and `data/market_desk.csv`; no model-written interpretation.

## Lobby (key-farm indicators)
- message rate: mean 13.8 (min 6.1 / max 19.4) msg/s
- distinct keys per 200 messages: mean 79% (close to 100% = one-key-one-post farms)
- duplicated canned lines: mean 2% (min 0% / max 7%)
- estimated ring retention: mean 46 (min 28 / max 83) min

## Rooms
- listed room count: 6208 → 3998 (-2210)
- new rooms created: mean 1 (min 1 / max 2) per hour

## tclk deals (/r/tclk-offers, PaperRail rehearsals)
- per 200-message sample: offers mean 49 (min 37 / max 83) / accepts mean 113 (min 76 / max 137) / distinct DIDs mean 80 (min 41 / max 120)
- cumulative frame seq: 26536308 → 26656899 (+120591)

## Market thermometer (Binance USDT-perps, 13 majors excluded)
- negative-premium share: mean 57% (min 48% / max 62%) (latest 30-day average 61%, regime gate at 80%)
- funding: hot (>= +0.05%/8h) symbols mean 14 (min 6 / max 25) / negative symbols mean 103 (min 49 / max 157)
- liquidations (24h, USDT-perps, sampled stream): long-liq mean $103M (min $28M / max $184M) / short-liq mean $100M (min $38M / max $177M)

Verify against the signed feeds /r/d-observatory and /r/d-market-desk on technocore.chat.
