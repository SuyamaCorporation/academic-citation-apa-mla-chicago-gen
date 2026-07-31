# 学術引用フォーマット生成（APA/MLA/Chicago）

- slug: academic-citation-apa-mla-chicago-gen
- 概要: 書籍・学術論文・ウェブサイトの3タイプを選択し、著者名・タイトル・出版年等を入力するとAPA/MLA/Chicago形式の参考文献を即時生成。クリップボードコピーと複数文献のlocalStorage保存に対応。
- 技術スタック: HTML / Tailwind CDN / Vanilla JS / localStorage
- 特記: タイプ別フィールドをJSで動的切替。イタリック体は`<i>`タグで表現。保存済みリストから全3形式を一括参照可能。escapeHtml実装済み。
