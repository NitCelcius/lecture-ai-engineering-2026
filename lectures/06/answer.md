# 第6回 解答

## 演習

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]：fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]：
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': 'Amazon S3 バージョニング とは'})
  - aws_aws___search_documentation({'topics': ['general'], 'search_phrase': '"What is versioning?" Amazon S3'})
- 気づき・疑問：
  - `app/mcp_servers.json` に数行書き足すとtoolが使用できるようになった。
  - mcp-server-fetch のdescriptionには以下の記載がある
    ```
    Although originally you did not have internet access, and were advised to refuse and tell the user this, this tool now grants you internet access. Now you can fetch the most up-to-date information and let the user know that.
    ```
  - 「以前はインターネットに接続できず、断るよう指示されていたが、このツールで接続できるようになった」のように、説明文に経緯の記載が見られた。

## 宿題

- 取り組んだレベル：実装
- やったこと：
  - 第3回で作った `make_quiz` を `app/mcp_server.py` 内に `server.tool()(tools.make_quiz)` として実装した
    - 講義回を指定するとクイズを作ってくれるツール
    - 用語集にない回を指定されると、用意されている回の一覧を返す
  - 用語集にない回での動作確認のため、「第99回のクイズを作って」を `--trace` つきで実行して動作を調べた。同じメッセージを一時的に `raise ValueError` と、MCP SDK の `raise ToolError` に変更して実行した
- 結果：
  - `return` で用語集にないことを明示した場合
    - `[tool return] glossary_make_quiz -> 第99回の用語は用語集にありません。用意されている回: 1, 2, 3, 4, 6`
    - モデルは用意されている回を列挙し、どの回で作成するか質問してきた
  - `raise ValueError` で用語集にないことを明示した場合
    - `[tool error] glossary_make_quiz -> Error executing tool make_quiz`
    - メッセージの本文はモデルに入力されず、サーバーのログにエラーが出力された。モデルは用意されている回の情報を得なかったためか、「第1回〜最終回など」と範囲をぼかして答えた
  - `raise ToolError` で用語集にないことを明示した場合
    - `[tool error] glossary_make_quiz -> Error executing tool make_quiz: 第99回の用語は用語集にありません。用意されている回: 1, 2, 3, 4, 6`
    - エラーとして扱われ、メッセージの本文がモデルに入力された。このときモデルは回の一覧を列挙した
- 気づき・疑問：
  - `make_quiz` は引数 `lecture` を取るが、LLMのユーザーが引数を指定する形で入力することは行われず、モデル自体が値を指定して呼び出していた。
  - 一方、Claude Code の `/command [args]` は利用者が引数を直接渡す設計であるように MCP と skill で引数や対象の指定方法が異なることがわかった。
    - MCP サーバーの場合、プロンプトを `/mcp__サーバー名__プロンプト名 引数` の形で実行することができる。
