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

---

# Composableな設計

Reactの設計において最も基礎的で最も重要

- Flatな設計よりTree構造を意識する
- 利用者から見て1つ1つのコンポーネントが大きすぎないこと

```tsx
// Tree構造
// ✅: 1つ1つのコンポーネントの責務が予想しやすく、ページ構造と対応してる
<>
  <Header>
    <UserMenu />
  </Header>
  <ContentsLayout>
    <Posts />
    <RecommendPosts />
  </ContentsLayout>
</>

// Flat構造
// 🤔: 隠蔽度が高すぎてそれぞれ実装を見ないと詳細がわからない
<>
  <UserHeader /> {/* 動的な要素は含まれてることがわからない */}
  <PostsContent /> {/* 何が含まれてるかわからない */}
</>
```

---

# Server/Client2つの世界を意識する

Dan先生の表現を借りると、RSCには[_2つの世界、2つのドア_](https://overreacted.io/what-does-use-client-do/#two-worlds-two-doors)がある

- ServerとClientはバンドルが分かれてる
- バンドルの境界を超える入り口を担うのが`"use client"`/`"use server"`

<div class="flex justify-center pt-5">
  <img src="/rsc-layer.png" alt="RSC Layer" class="h-70">
</div>

---

# データとUIが凝集されたコンポーネント

独立したコンポーネントを組み合わせてTree構造を作る

- 最小限のデータとそれを参照するUIをまとめてコンポーネントにする
  - [Container/Presentationalパターン](https://zenn.dev/akfm/books/nextjs-basic-principle/viewer/part_2_container_presentational_pattern)で言うContainer
  - 大き過ぎると読みづらい、小さ過ぎると組み合わせづらい

```tsx
// ページではなく、末端の小さなコンポーネントにデータフェッチを隠蔽する
export async function PostContainer({ postId }: { postId: string }) {
  // 最小限のデータ
  const post = await getPost(postId);

  // データを参照するUI（Container/Presentationalパターン準拠の例）
  return <PostPresentation post={post}>...</PostPresentation>;
}
```

---

# 「状態」を疑う

本当にそれは状態なのか？

- 安易な`useEffect()`同様、安易な`useState()`もコンポーネントを複雑にする
- 「ライブラリを入れすぎないこと」「しかし必要なライブラリは入れてその思想に乗っかること」が良いバランス
  - form: react-hook-formなど
  - UIロジック: shadcn/uiやRadixなど
- 状態が多くなってきたらコンポーネントを分割する
  - 個人的にはhooksが10個に近づいてくると辛い

---

# Storybook駆動開発

Storybookは今やテスティングツール

- 小さなコンポーネントをいくつも作りStorybookで確認する
  - `play`関数でインタラクションやUI構造をテストする
- Next.jsではそれらを組み合わせることに集中する
- StorybookのRSC対応はコストが高すぎる
  - 実態は単なるAsync Client Componentsとして実行してるだけ（「対応」とは...？）

---
layout: section
---

# End
