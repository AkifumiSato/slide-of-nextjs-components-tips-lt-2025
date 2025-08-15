---
theme: default
background: https://images.unsplash.com/photo-1605712916066-e143c317df72?q=80&w=2374&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=M3wxMjA3fDB8MHxwaG90by1wYWdlfHx8fGVufDB8fHx8fA%3D%3D
class: text-center
highlighter: shiki
lineNumbers: false
colorSchema: "dark"
drawings:
  persist: false
transition: slide-left
title: RSCでコンポーネントを健全に保つ勘所
mdc: true
---

# RSCでコンポーネントを<br>健全に保つ勘所

in Findy's event 202508

---

# Profile

<div class="pb-5">
  <img src="https://avatars.githubusercontent.com/u/25711332?v=4" width="100" height="100">
</div>

```jsonc
// profile.jsonc
{
  "name": "佐藤 昭文",
  "alias": ["akfm_sato", "あっきー"],
  "job": "フロントエンドエキスパート",
  "tags": ["Next.js", "React", "Test", "リーン開発"],
  "sns": {
    "x": "akfm_sato",
    "zenn.dev": "akfm",
  },
}
```

---

# テーマ: AI Agent時代の『実践Next.js』

AI Agent時代における、Next.jsの開発のあり方について

- 日中話したこと
  - Next.js×AI駆動開発の実践的なテクニック
  - 僕が実践してる開発のテクニック
- 今から話すこと
  - **コンポーネントを健全に保つ勘所**
- 今日話さないこと
  - 『Next.jsの考え方』にある内容
  - Next.jsの最新動向
