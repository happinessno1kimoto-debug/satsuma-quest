# 薩摩クエスト 灰の大王と十字の珠

鹿児島の地理・特産品・歴史を、冒険しながら学べるブラウザRPG。

## 構成
- `public/index.html` … ゲーム本体（1ファイル）
- `public/img/` … キャラクター・モンスター・歩きキャラの画像
- `public/bgm/` … BGM（mp3）
- `wrangler.jsonc` … Cloudflare Workers（静的ファイル配信）の設定

`main` に push すると Cloudflare が自動で公開し直します。
セーブはブラウザ（localStorage）に保存されます。
