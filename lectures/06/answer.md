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
  - app/mcp_agent.py は変えずに、app/mcp_servers.json に書き足すだけで、モデルに見えるツールが 1個 → 2個 → 7個 と増えた。command を書いた fetch は「コマンドで起動」、url を書いた aws は「URL に接続」と表示された。
  - ツール名は glossary_search_glossary、fetch_fetch、aws_aws___search_documentation となり、AWS のツールは aws が二重になっていた。
  - 一覧に表示された説明文には、モデルへの指示も含まれていた（fetch の「this tool now grants you internet access」、AWS の「answer directly from it」など）。
  - 入力トークンは、STEP 2 が 715（ツール1個・モデル応答2回）、STEP 3 が 2,230（2個・2回）、STEP 4 が 11,153（7個・3回）だった。
  - 疑問：STEP 4 では、1回目に「Amazon S3 バージョニング 概要」、2回目に「Using versioning in S3 buckets」で検索していた（モデル応答3回）。なぜ検索し直したのか。説明文で検索語を英語にするよう指定すれば、1回で済むのか。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` を1行追加し、get_lecture_summary を MCP のツールとして公開した。エージェント側（app/mcp_agent.py・app/mcp_servers.json）は変更していない。
- 結果：
  - git status：変更されたファイルは app/mcp_server.py だけだった
  - --list-tools：ツールが7個から8個になり、glossary_get_lecture_summary（引数 lecture: integer）が増えた
  - --trace「第2回では何を学びますか？」：glossary_get_lecture_summary({'lecture': 2}) が呼ばれ、「第2回では、『ファインチューニングとLoRA』について学びます」と回答した
  - uv run pytest -q：21 passed
- 気づき・疑問：
  - サーバー側の app/mcp_server.py に1行足しただけで、エージェント側を変えずに、一覧にツールが増え、質問で呼ばれた。
  - app/tools.py の get_lecture_summary の docstring と、一覧に表示された説明文は同じ文だった。型ヒントの lecture: int は、一覧では引数の型 integer として表示されていた。
  - 質問では「第2回」と書いたが、引数には整数の 2 が渡されていた。
  - 宿題の実行の入力トークンは 5,942（ツール8個・モデル応答2回）で、ツール7個だった STEP 4 の 11,153 より少なかった。入力トークンは、ツールの数だけでは決まっていなかった。
  - 疑問：説明文には「『第3回では何を学ぶ？』のように、回の内容や関係を聞かれたときに使う」と書かれていた。用語集の検索ではなく get_lecture_summary が選ばれたのは、この説明文によるものか。
  - 疑問：app/tools.py を見ると、存在しない回には「第◯回の要点はまだありません。用意されている回: …」という文字列を返す作りになっていた。この文字列を受け取ったモデルがどう答えるのかは、まだ確かめていない。
