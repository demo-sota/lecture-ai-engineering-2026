# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'search_phrase': 'Amazon S3 バージョニング 概要', 'topics': ['general']})
  - aws_aws___search_documentation({'search_phrase': 'Using versioning in S3 buckets', 'topics': ['general']})
- 気づき・疑問：
  - エージェントのコード（app/mcp_agent.py）は変えずに、app/mcp_servers.json に書き足すだけでツールが増えた。設定に command があれば Codespaces の中でサーバーを起動し、url があれば AWS が動かしているサーバーに接続していた。
  - ツール名は「サーバー名_ツール名」になる。AWS のツールは元の名前が aws___ で始まるため、aws_aws___search_documentation と二重になった。
  - 公開されているサーバーの説明文には、モデルへの指示（fetch の「インターネットにアクセスできるようになった」、AWS の「検索結果のチャンクから直接答える」など）が含まれ、そのままモデルに渡っていた。足す前に提供元を確認する必要があると感じた。
  - ツールを足すほど入力トークンが増えた（STEP 2：715 → STEP 3：2,230 → STEP 4：11,153）。
  - 疑問：STEP 4 では、モデルが最初に日本語で検索し、そのあと英語で検索し直していた（モデル応答3回）。説明文で検索語を英語にするよう指定すれば、1回で済むのか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎 / 実装 / 発展
- やったこと：
- 結果：
- 気づき・疑問：