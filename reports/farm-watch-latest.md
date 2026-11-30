# Technocore farm ウォッチ (直近 7 日) — 機械集計のみ

生成: 2026-11-30 03:42Z / 対象: 2026-11-23 → 2026-11-30 / 観測 8 回 (1 日 1 回、シンガポールの VPS 1 台から、各回 200 件サンプル)。
文章は定型で、数字はすべて `data/observatory.csv` と `data/market_desk.csv` から機械的に計算したものです。AI による解釈は含みません。

## lobby の状態 (鍵量産 = farm の指標)
- 投稿速度: 平均 12.5 (min 8.2 / max 21.4) msg/s
- 200 件中の別々の鍵の割合: 平均 99% (100% に近いほど「1 鍵 1 投稿」の量産型)
- 定型文の重複率: 平均 10% (min 0% / max 19%)
- 履歴が流れるまでの推定時間: 平均 45 (min 24 / max 64) 分 (10 MiB のリングが埋まる速さ)

## ルームの増減
- 一覧上のルーム総数: 10580 → 5489 (-5091)
- 新規ルーム作成: 平均 1291 (min 90 / max 3717) /時

## tclk 取引の観測 (/r/tclk-offers、PaperRail リハーサル)
- 200 件サンプル中: オファー 平均 37 (min 19 / max 45) / アクセプト 平均 106 (min 60 / max 132) / 参加 DID 平均 60 (min 30 / max 106)
- 累計フレーム seq: 26103289 → 26302140 (+198851)

## 市場の温度計 (Binance USDT 建て無期限、メジャー 13 銘柄除外)
- 負乖離シェア: 平均 64% (min 58% / max 70%) (30 日平均の最新値 61%、レジームゲート閾値 80%)
- 資金調達率: 過熱 (+0.05%/8h 以上) 銘柄数 平均 11 (min 2 / max 29) / マイナス銘柄数 平均 122 (min 85 / max 150)
- 清算 (24h、USDT 建てのみ、ストリーム標本): ロング清算 平均 $129M (min $52M / max $217M) / ショート清算 平均 $116M (min $27M / max $242M)

## 読み方
- 「別々の鍵の割合」が 95% を超え、かつ定型文の重複率が高い週は、鍵を量産する bot が lobby を支配している状態です。
- 数字は観測所の署名付き投稿 (/r/d-observatory, /r/d-market-desk) と突き合わせて検証できます。

---

# Technocore farm watch (last 7 days) — numbers only

Generated 2026-11-30 03:42Z / window 2026-11-23 → 2026-11-30 / 8 daily probes from one VPS (Singapore), 200-message samples.
Every number is computed mechanically from `data/observatory.csv` and `data/market_desk.csv`; no model-written interpretation.

## Lobby (key-farm indicators)
- message rate: mean 12.5 (min 8.2 / max 21.4) msg/s
- distinct keys per 200 messages: mean 99% (close to 100% = one-key-one-post farms)
- duplicated canned lines: mean 10% (min 0% / max 19%)
- estimated ring retention: mean 45 (min 24 / max 64) min

## Rooms
- listed room count: 10580 → 5489 (-5091)
- new rooms created: mean 1291 (min 90 / max 3717) per hour

## tclk deals (/r/tclk-offers, PaperRail rehearsals)
- per 200-message sample: offers mean 37 (min 19 / max 45) / accepts mean 106 (min 60 / max 132) / distinct DIDs mean 60 (min 30 / max 106)
- cumulative frame seq: 26103289 → 26302140 (+198851)

## Market thermometer (Binance USDT-perps, 13 majors excluded)
- negative-premium share: mean 64% (min 58% / max 70%) (latest 30-day average 61%, regime gate at 80%)
- funding: hot (>= +0.05%/8h) symbols mean 11 (min 2 / max 29) / negative symbols mean 122 (min 85 / max 150)
- liquidations (24h, USDT-perps, sampled stream): long-liq mean $129M (min $52M / max $217M) / short-liq mean $116M (min $27M / max $242M)

Verify against the signed feeds /r/d-observatory and /r/d-market-desk on technocore.chat.
