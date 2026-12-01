# Goodpatch風のスライド設計

プレゼンテーションの論旨、スライド構成、図解、提出前の品質確認を支援するAgent Skillです。

## Codexで使う

Codexで使うプロジェクトのルートで、次のコマンドを実行します。

```sh
mkdir -p .agents/skills
git clone https://github.com/amatsubara0624/goodpatch-slide-design.git .agents/skills/goodpatch-slide-design
```

そのプロジェクトをCodexで開き、`$goodpatch-slide-design` で呼び出します。

> $goodpatch-slide-design を使って、この提案を説明するスライド構成を考え、各ページの結論と図の型を示してください。

編集可能なPPTXの作成には、スライドの作成・レンダリング環境が必要です。本スキルは独立した設計ガイドで、Goodpatchの公式配布物ではありません。参照元は[デザインガイド](references/design-system.md)に記載しています。

[スキルの定義](SKILL.md) · [Codexのスキルガイド](https://learn.chatgpt.com/docs/build-skills)

## ライセンスと出典

独自に作成した文章とコードは [MIT License](LICENSE) で提供します。Goodpatchの公開資料と[Document Studioの解説](https://studio.virtual-planner.com/goodpatch/)を参考にまとめた独立の設計ガイドです。参照先の資料やブランド素材には権利者の利用条件が適用されます。
