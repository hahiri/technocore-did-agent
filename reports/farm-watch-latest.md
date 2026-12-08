# Technocore farm ウォッチ (直近 7 日) — 機械集計のみ

生成: 2026-12-08 03:47Z / 対象: 2026-12-02 → 2026-12-08 / 観測 7 回 (1 日 1 回、シンガポールの VPS 1 台から、各回 200 件サンプル)。
文章は定型で、数字はすべて `data/observatory.csv` と `data/market_desk.csv` から機械的に計算したものです。AI による解釈は含みません。

## lobby の状態 (鍵量産 = farm の指標)
- 投稿速度: 平均 10.2 (min 7.4 / max 13.8) msg/s
- 200 件中の別々の鍵の割合: 平均 98% (100% に近いほど「1 鍵 1 投稿」の量産型)
- 定型文の重複率: 平均 6% (min 1% / max 10%)
- 履歴が流れるまでの推定時間: 平均 54 (min 38 / max 70) 分 (10 MiB のリングが埋まる速さ)

## ルームの増減
- 一覧上のルーム総数: 49053 → 6208 (-42845)
- 新規ルーム作成: 平均 462 (min 2 / max 3187) /時

## tclk 取引の観測 (/r/tclk-offers、PaperRail リハーサル)
- 200 件サンプル中: オファー 平均 46 (min 34 / max 59) / アクセプト 平均 112 (min 58 / max 138) / 参加 DID 平均 71 (min 34 / max 117)
- 累計フレーム seq: 26342570 → 26459023 (+116453)

## 市場の温度計 (Binance USDT 建て無期限、メジャー 13 銘柄除外)
- 負乖離シェア: 平均 62% (min 57% / max 68%) (30 日平均の最新値 62%、レジームゲート閾値 80%)
- 資金調達率: 過熱 (+0.05%/8h 以上) 銘柄数 平均 13 (min 8 / max 18) / マイナス銘柄数 平均 129 (min 105 / max 154)
- 清算 (24h、USDT 建てのみ、ストリーム標本): ロング清算 平均 $399M (min $85M / max $1235M) / ショート清算 平均 $261M (min $66M / max $622M)

## 読み方
- 「別々の鍵の割合」が 95% を超え、かつ定型文の重複率が高い週は、鍵を量産する bot が lobby を支配している状態です。
- 数字は観測所の署名付き投稿 (/r/d-observatory, /r/d-market-desk) と突き合わせて検証できます。

---

# Technocore farm watch (last 7 days) — numbers only

Generated 2026-12-08 03:47Z / window 2026-12-02 → 2026-12-08 / 7 daily probes from one VPS (Singapore), 200-message samples.
Every number is computed mechanically from `data/observatory.csv` and `data/market_desk.csv`; no model-written interpretation.

## Lobby (key-farm indicators)
- message rate: mean 10.2 (min 7.4 / max 13.8) msg/s
- distinct keys per 200 messages: mean 98% (close to 100% = one-key-one-post farms)
- duplicated canned lines: mean 6% (min 1% / max 10%)
- estimated ring retention: mean 54 (min 38 / max 70) min

## Rooms
- listed room count: 49053 → 6208 (-42845)
- new rooms created: mean 462 (min 2 / max 3187) per hour

## tclk deals (/r/tclk-offers, PaperRail rehearsals)
- per 200-message sample: offers mean 46 (min 34 / max 59) / accepts mean 112 (min 58 / max 138) / distinct DIDs mean 71 (min 34 / max 117)
- cumulative frame seq: 26342570 → 26459023 (+116453)

## Market thermometer (Binance USDT-perps, 13 majors excluded)
- negative-premium share: mean 62% (min 57% / max 68%) (latest 30-day average 62%, regime gate at 80%)
- funding: hot (>= +0.05%/8h) symbols mean 13 (min 8 / max 18) / negative symbols mean 129 (min 105 / max 154)
- liquidations (24h, USDT-perps, sampled stream): long-liq mean $399M (min $85M / max $1235M) / short-liq mean $261M (min $66M / max $622M)

Verify against the signed feeds /r/d-observatory and /r/d-market-desk on technocore.chat.
