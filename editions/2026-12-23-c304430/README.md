# Stacks Project 日本語訳，2026年12月23日版

英語の原書の2026年12月17日の改訂 [`c304430680`](https://github.com/stacks/stacks-project/tree/c304430680067bbf297f5de395d173e0d2e42e3a) にもとづく。翻訳は AI によるもので，英語の原書が優先する。

| ファイル | 内容 |
|---|---|
| `src/` | 全巻の LaTeX ソース：`reader.tex` が親ファイル，116章がそれぞれ一つのファイル，`index.tex` は英語と並べた索引，`appendix_1_glossary.tex` と `appendix_2_notation.tex` は二つの付録，`fdl-body.tex` は許諾書の英語の原文 |
| `CHANGES_2026-12.tsv` | 2026年12月8日から17日までの原書の変更の一覧 |
| `TERMS.tsv` | 用語集の表 |
| `REFERENCES_CORRECTED.tsv` | 英語の原書で章の名と番号が合わず，この翻訳で改めた13の参照 |
| `CONTRIBUTORS`，`COPYING` | 原書の貢献者の名簿と許諾書 |
| `SOURCES.sha256` | ソースのチェックサム |

## 組版

TeX Live または MiKTeX（XeLaTeX，BibTeX，xeCJK，xy-pic，hyperref）と，TeX Gyre Termes，TeX Gyre Heros，Latin Modern，原ノ味明朝・角ゴシック，
Noto Serif CJK SC（人名の漢字）が必要である。`src` で次を順に実行する。

```text
xelatex reader
bibtex reader
xelatex reader
xelatex reader
xelatex reader
```

一回に五分から十分かかる。この翻訳から他の言語に訳したり，手を加えたりするときは，`src` の各章から始めるとよい。式，ラベル，参照は原書と
同じで，その間の文だけを扱えばよい。

## 制作

- 原書：Aise Johan de Jong および `CONTRIBUTORS` に掲げる人々。
- 最初の翻訳：OpenAI Codex，GPT-5.6 Sol，推論強度 ultra（2026年9月）。
- この版：Claude Opus 5.6（Anthropic）。変更箇所の翻訳と読み直し，用語集と記法の付録は推論強度 high，その他の作業は推論強度 max。

許諾：原書と同じく，GNU 自由文書利用許諾契約書 第1.2版またはそれ以降の版。
