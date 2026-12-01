# Goodpatch風のスライド設計

プレゼンテーションの論旨、スライド構成、図解、提出前の品質確認を支援するAgent Skillです。

## Codexで使う

リポジトリを取得し、`SKILL.md` と付属ファイルをまとめたフォルダを、利用するプロジェクトの `.agents/skills/` に置きます。

```sh
mkdir -p .agents/skills
git clone https://github.com/amatsubara0624/goodpatch-slide-design.git .agents/skills/goodpatch-slide-design
```

インストール後は `$goodpatch-slide-design` で呼び出せます。

> $goodpatch-slide-design を使って、この提案を説明するスライド構成を考え、各ページの結論と図の型を示してください。

編集可能なPPTXの作成には、スライドの作成・レンダリング環境が必要です。本スキルは独立した設計ガイドで、Goodpatchの公式配布物ではありません。参照元は[デザインガイド](references/design-system.md)に記載しています。

[スキルの定義](SKILL.md) · [Codexのスキルガイド](https://learn.chatgpt.com/docs/build-skills)
