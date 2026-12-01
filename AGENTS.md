# AGENTS.md

学習ゲームの共通部品 game-core（core.js）の置き場。読むゲームは `../game-core/core.js`（同じサイト）から読む。詳しくは GAME-CORE.md。
Claude・Codex・Gemini・Copilot など、どの AI でも、人でも、ここから読み始める。

## 決まり

- `core.js` を手で直さない。正は satou-aaaaa/shared-workflows の `template/core/core.js`。直したら Template sync（毎晩）か `node scripts/sync-template.mjs ../game-core` で写す。
- main は Ruleset で守られている（必須チェック qa / qa・scan / scan）。PR の qa / qa は、読むゲーム（shared-workflows の `scripts/core-remote.txt`）の QA をこの PR の core.js で回す。
- 読むゲームを足す・外すのは shared-workflows の `scripts/core-remote.txt`。
- PR の作り方・全体のきまりは shared-workflows の `routines/pr.md`・`routines/common.md`。
