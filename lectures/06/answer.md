# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})
- 気づき・疑問：
  - 第5回までのエージェント（app.agent）には search_materials と make_quiz の2個のツールが見えたが、MCP のエージェントに見えたのは glossary_search_glossary の1個だけだった。モデルに見えるのは、サーバー（app/mcp_server.py）が公開したツールだけ。説明文は tools.py の search_glossary の docstring と同じで、関数ツールと同じ形（名前・説明文・引数）でモデルに渡っていた。
  - STEP 2 は、第3回と同じ質問・同じ検索語・同じモデル応答回数（2回）で、答えも同じだった。入力トークンは第3回の 923（ツール3個）から 715（ツール1個）に減った。
  - 設定ファイルにサーバーを書き足すだけで、コードを変えずにツールが 1 → 2 → 7 個に増えた。入力トークンも STEP 2〜4 で 715 → 2,230 → 6,359 と増えた。外部サーバーの説明文が長いことと、ページ本文や検索結果が渡ることによる。
  - fetch_fetch の説明文には「このツールでインターネットにアクセスできるようになった」というモデルへの指示があった。AWS のツールの説明文にも「検索結果から直接答える」「トピックは1つに絞る」といった指示があり、モデルはそのとおりに、英語の検索語・トピック general で1回だけ検索して答えた。外部サーバーの説明文は、作者が書いた指示としてモデルに働く。出所を確認してから足す必要がある。
  - fetch は、ページを取得する前に robots.txt を確認していた（既定の動作）。AWS の read_documentation は、取得先が AWS のドキュメントなどに限られていた。
  - STEP 4 で AWS に送られたのは、[tool call] の引数（モデルが作った英語の検索語）だった。
  - 7個のツールをつないだ状態で STEP 2 と同じ質問をすると、呼ばれたツール・検索語・答えは同じなのに、入力トークンが 715 → 5,383 に増えた。使わないツールの説明文も毎回モデルに送られるため、つなぐサーバーを増やすほど、すべての質問の費用が増える。ツールの選び方は正しいままだった。  

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：
  - app/mcp_server.py の TODO の下に `server.tool()(tools.get_lecture_summary)` の1行を書き足し、用語集サーバーで get_lecture_summary も公開した。エージェント側（app/mcp_servers.json と app/mcp_agent.py）は変えていない。
  - `git status` で、変更されたファイルが app/mcp_server.py だけであることを確認した。
- 結果：
  - `--list-tools` で、ツールが 7 個から 8 個に増え、glossary_get_lecture_summary が表示された。説明文は tools.py の docstring と同じで、引数は {"lecture": {"title": "Lecture", "type": "integer"}}。
  - 「第2回では何を学びますか？」の [tool call]：glossary_get_lecture_summary({'lecture': 2})。「第2回」を整数の 2 に直して渡していた。サーバーが data/lectures/02.md の内容を返し、モデルはそれをもとに第2回の内容（事前学習とファインチューニング、SFT、PEFT と LoRA、QLoRA、Colab での演習）を答えた。モデル応答 2 回、入力 5,942 tokens / 出力 199 tokens。
  - `uv run pytest -q`：24 passed。
- 気づき・疑問：
  - エージェントは起動するたびにサーバーへツールの一覧を問い合わせるので、サーバー側に1行足すだけで、エージェント側を変えずにツールが使えるようになった。ツールを足したり直したりする作業を、サーバー側だけで済ませられる。
  - app/mcp_agent.py の指示文には、最初から「回の内容を聞かれたら get_lecture_summary を使う」と書かれていたが、宿題の前はサーバーがこのツールを公開していなかった。指示文と、サーバーが公開するツールは別々に管理されるので、ずれていないかを確認する必要がある。
  - 指示文には「答える前に必ず search_glossary で用語集を確認する」ともあるが、今回は search_glossary を呼ばずに get_lecture_summary だけで答えた。第3回の make_quiz のときと同じく、モデルは質問に合う指示を選んで従っているように見えた。