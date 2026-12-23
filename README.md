# Stacks Project 日本語訳

[Stacks Project](https://stacks.math.columbia.edu/) は，代数スタックと，それを定義するために必要な代数幾何を扱う，公開の参考書である。ここにあるのはその完全な
日本語訳で，116章，用語索引，参考文献からなり，全7332ページ，英語の原書の2026年12月17日の改訂 [`c304430680`](https://github.com/stacks/stacks-project/tree/c304430680067bbf297f5de395d173e0d2e42e3a) に
もとづく。

**[全巻を読む（PDF）](https://github.com/KokunoYumeto/stacks-ja-jp/releases/download/ja-jp-2026.12.23-c304430-r1/Stacks_Project_ja-JP_116_Chapters_2026-12-23.pdf)** ・ [2026年12月23日版](https://github.com/KokunoYumeto/stacks-ja-jp/releases/tag/ja-jp-2026.12.23-c304430-r1) ・ [各章のソース](editions/2026-12-23-c304430/src/)

翻訳は AI によるものである。訳文と原書が食い違うときは，英語の原書が正しい。誤りに気づいたら
[issues](https://github.com/KokunoYumeto/stacks-ja-jp/issues) で知らせてほしい。

## 2026年12月23日版の内容

- 12月8日から17日にかけて，Stacks Project は74章を訂正した。その大半は数学上の訂正である。これらをすべて対応する箇所に
  取り入れた。変更854箇所，追加202箇所，削除89箇所（[一覧](editions/2026-12-23-c304430/CHANGES_2026-12.tsv)）。
- 一つの用語には全巻を通して一つの訳語を用いる。本書で定義される1431の用語を，全巻の本文と照らし合わせた。
- 他の章を引くときは，その章の本書での題を示す。本文や式に残っていた英語の語句を訳した。英語の原書で章の名と番号が合わない
  13箇所の参照は，正しい箇所を指すように改めた（[一覧](editions/2026-12-23-c304430/REFERENCES_CORRECTED.tsv)）。
- 巻末に二つの付録を加えた。用語集は主な用語333語を Stacks Project のタグと日本語の文献とともに掲げ，「記法と規約」は本書の記法と
  翻訳にあたって定めたことをまとめる。索引は，定義のある用語を英語と並べる。

PDF はエラーなしで組版され，参照はすべて解決し，欠けた文字はない。

## ダウンロード

| ファイル | 内容 |
|---|---|
| [Stacks_Project_ja-JP_116_Chapters_2026-12-23.pdf](https://github.com/KokunoYumeto/stacks-ja-jp/releases/download/ja-jp-2026.12.23-c304430-r1/Stacks_Project_ja-JP_116_Chapters_2026-12-23.pdf) | 全巻 |
| [Stacks_Project_ja-JP_116_Chapters_2026-12-23.tex](https://github.com/KokunoYumeto/stacks-ja-jp/releases/download/ja-jp-2026.12.23-c304430-r1/Stacks_Project_ja-JP_116_Chapters_2026-12-23.tex) | 全巻を収めた一つの LaTeX ファイル |
| [Stacks_Project_ja-JP_116_Chapters_2026-12-23_source.zip](https://github.com/KokunoYumeto/stacks-ja-jp/releases/download/ja-jp-2026.12.23-c304430-r1/Stacks_Project_ja-JP_116_Chapters_2026-12-23_source.zip) | 各章のソース，本の枠組み，組版の手順 |
| [CHANGES_2026-12.tsv](https://github.com/KokunoYumeto/stacks-ja-jp/releases/download/ja-jp-2026.12.23-c304430-r1/CHANGES_2026-12.tsv) | 2026年12月の変更の一覧（章，命題，タグ，変更前と変更後の英語） |

組版の手順は[この版の説明](editions/2026-12-23-c304430/README.md)にある。

## オンラインで読む

[五か国語のオンライン版](https://kokunoyumeto.github.io/stacks-reader/)には，英語，フランス語，中国語，日本語，韓国語があり，原書のタグも付いている。2026年12月23日からは，
本版の本文（2026年12月17日の改訂 `c304430680` による）を示している。

## 以前の版

- [2026年9月19日版](https://github.com/KokunoYumeto/stacks-ja-jp/releases/tag/ja-jp-2026.09.19-full116-r1)，2026年7月28日の改訂 `a04446e57e` による
  （[ソース](editions/2026-09-19-full116/)）。

## 出典と謝辞

- 原書：[Stacks Project](https://stacks.math.columbia.edu/)，Aise Johan de Jong および [CONTRIBUTORS](editions/2026-12-23-c304430/CONTRIBUTORS) に掲げる人々。
- 最初の翻訳（2026年9月）：OpenAI Codex，GPT-5.6 Sol，推論強度 ultra。
- 2026年12月23日版：変更箇所の翻訳と読み直し，用語集と記法の付録は Claude Opus 5.6（Anthropic），推論強度 high。方法，訳語の統一，組版，検査は
  Claude Opus 5.6，推論強度 max。
- 他の言語の翻訳：[フランス語](https://github.com/KokunoYumeto/stacks-fr)，[中国語](https://github.com/KokunoYumeto/stacks-zh-hans-cn)，[韓国語](https://github.com/KokunoYumeto/stacks-ko-kr)。

この翻訳は独立したもので，Stacks Project の公式の出版物ではなく，その承認も受けていない。

## 許諾

原書と同じく，GNU 自由文書利用許諾契約書（GNU Free Documentation License）第1.2版，またはそれ以降の版。変更不可部分，表表紙文，裏表紙文は
ない。全文は [COPYING](editions/2026-12-23-c304430/COPYING) にある。
