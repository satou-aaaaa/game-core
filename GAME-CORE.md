# game-core の置き場

学習ゲームの共通部品 game-core（`core.js`）を、同じサイトの1か所（https://satou-aaaaa.github.io/game-core/core.js）に置くリポジトリです。ゲームではありません。

- 試し（2026-12-01 satou さん「5本で試す」）。読むゲームは shared-workflows の `scripts/core-remote.txt` に書いたものだけで、ほかのゲームは今までどおり index.html に写しています。
- `core.js` は shared-workflows の `template/core/core.js` の写しです。**ここでは直しません。** ひな形を直すと、Template sync が毎晩この置き場へ PR を出します（このファイルがあることが、置き場の目印です）。
- PR の検査（qa / qa）は、読むゲームの QA をその PR の `core.js` で全部回します（shared-workflows の `core-canary.yml`）。通れば GitHub の自動マージでマージされ、Pages に出ます。
- 壊れたときは、この置き場の直前の PR を戻す（revert）か、`scripts/core-remote.txt` からゲームを外して写し直します（次の写しで元の写す形に戻る）。
