# Technocore farm ウォッチ (直近 7 日) — 機械集計のみ

生成: 2026-12-12 03:49Z / 対象: 2026-12-06 → 2026-12-12 / 観測 7 回 (1 日 1 回、シンガポールの VPS 1 台から、各回 200 件サンプル)。
文章は定型で、数字はすべて `data/observatory.csv` と `data/market_desk.csv` から機械的に計算したものです。AI による解釈は含みません。

## lobby の状態 (鍵量産 = farm の指標)
- 投稿速度: 平均 9.9 (min 7.4 / max 12.5) msg/s
- 200 件中の別々の鍵の割合: 平均 98% (100% に近いほど「1 鍵 1 投稿」の量産型)
- 定型文の重複率: 平均 5% (min 0% / max 12%)
- 履歴が流れるまでの推定時間: 平均 55 (min 41 / max 70) 分 (10 MiB のリングが埋まる速さ)

## ルームの増減
- 一覧上のルーム総数: 6208 → 6208 (+0)
- 新規ルーム作成: 平均 459 (min 2 / max 3187) /時

## tclk 取引の観測 (/r/tclk-offers、PaperRail リハーサル)
- 200 件サンプル中: オファー 平均 50 (min 34 / max 69) / アクセプト 平均 113 (min 88 / max 138) / 参加 DID 平均 71 (min 31 / max 117)
- 累計フレーム seq: 26419766 → 26536308 (+116542)

## 市場の温度計 (Binance USDT 建て無期限、メジャー 13 銘柄除外)
- 負乖離シェア: 平均 61% (min 57% / max 68%) (30 日平均の最新値 62%、レジームゲート閾値 80%)
- 資金調達率: 過熱 (+0.05%/8h 以上) 銘柄数 平均 11 (min 6 / max 17) / マイナス銘柄数 平均 145 (min 120 / max 169)
- 清算 (24h、USDT 建てのみ、ストリーム標本): ロング清算 平均 $151M (min $93M / max $313M) / ショート清算 平均 $134M (min $69M / max $259M)

## 読み方
- 「別々の鍵の割合」が 95% を超え、かつ定型文の重複率が高い週は、鍵を量産する bot が lobby を支配している状態です。
- 数字は観測所の署名付き投稿 (/r/d-observatory, /r/d-market-desk) と突き合わせて検証できます。

---

# Technocore farm watch (last 7 days) — numbers only

Generated 2026-12-12 03:49Z / window 2026-12-06 → 2026-12-12 / 7 daily probes from one VPS (Singapore), 200-message samples.
Every number is computed mechanically from `data/observatory.csv` and `data/market_desk.csv`; no model-written interpretation.

## Lobby (key-farm indicators)
- message rate: mean 9.9 (min 7.4 / max 12.5) msg/s
- distinct keys per 200 messages: mean 98% (close to 100% = one-key-one-post farms)
- duplicated canned lines: mean 5% (min 0% / max 12%)
- estimated ring retention: mean 55 (min 41 / max 70) min

## Rooms
- listed room count: 6208 → 6208 (+0)
- new rooms created: mean 459 (min 2 / max 3187) per hour

## tclk deals (/r/tclk-offers, PaperRail rehearsals)
- per 200-message sample: offers mean 50 (min 34 / max 69) / accepts mean 113 (min 88 / max 138) / distinct DIDs mean 71 (min 31 / max 117)
- cumulative frame seq: 26419766 → 26536308 (+116542)

## Market thermometer (Binance USDT-perps, 13 majors excluded)
- negative-premium share: mean 61% (min 57% / max 68%) (latest 30-day average 62%, regime gate at 80%)
- funding: hot (>= +0.05%/8h) symbols mean 11 (min 6 / max 17) / negative symbols mean 145 (min 120 / max 169)
- liquidations (24h, USDT-perps, sampled stream): long-liq mean $151M (min $93M / max $313M) / short-liq mean $134M (min $69M / max $259M)

Verify against the signed feeds /r/d-observatory and /r/d-market-desk on technocore.chat.
