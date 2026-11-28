# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：`glossary_search_glossary`
- STEP 2 の [tool call]：`[tool call]   glossary_search_glossary({'query': '3レベル'})`
- STEP 3 の [tool call]：`[tool call]   fetch_fetch({'url': 'https://modelcontextprotocol.io/'})`
- STEP 4 の [tool call]：`[tool call]   aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview', 'topics': ['general']})`
- 気づき・疑問：MCP サーバーのツール名にはサーバー名が接頭辞として付き、呼び出し時にはモデルが決めた引数も trace に表示される。STEP 3 は fetch サーバー、STEP 4 は AWS Knowledge サーバーが呼び出された。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

### 基礎

- 取り組んだレベル：基礎
- やったこと：`app/mcp_server.py` に `server.tool()(tools.get_lecture_summary)` を追加して、講義要約ツールを公開した。
- 結果：一覧に `glossary_get_lecture_summary` が増え、「第2回では何を学びますか？」で `[tool call]   glossary_get_lecture_summary({'lecture': 2})` が呼ばれ、第2回の要点が返った。

### 実装

- 取り組んだレベル：実装
- やったこと：`app/mcp_server.py` に `server.tool()(tools.make_quiz)` を追加して、確認クイズのツールを公開した。範囲外の回へのメッセージは既存の `make_quiz` に実装されていた。
- 結果：「第99回のクイズを作って」に対し、`[tool call]   glossary_make_quiz({'lecture': 99})` が呼ばれ、`[tool return] glossary_make_quiz -> 第99回の用語は用語集にありません。…` がモデルに渡った。モデルはクイズを作れない理由を説明した。`uv run --env-file .env pytest -q` は 28 件すべて成功した。

### 発展

- 取り組んだレベル：発展
- やったこと：2026-11-28に[Claude Code公式のMCPドキュメント](https://code.claude.com/docs/en/mcp)を確認し、演習の `app/mcp_servers.json` と設定方法を比較した。
- 結果：
  - 設定場所：Claude Codeでは `claude mcp add` コマンドで登録できる。local/userスコープの設定は `~/.claude.json`、チームで共有するprojectスコープはプロジェクトルートの `.mcp.json` に置く。localは現在のプロジェクトのみ、userは全プロジェクトで有効。
  - コマンド起動：`claude mcp add --transport stdio <name> -- <command> [args...]`。演習と同様にコマンドと引数を指定するが、Claude CodeのCLIでは `--` で起動コマンドを区切る。
  - URL接続：`claude mcp add --transport http <name> <url>`。JSONで書く場合は `"type": "http"` と `"url"` が必要で、`url` だけではエラーになる。
  - 比較：演習の `app/mcp_servers.json` はこの講座のエージェント専用の設定で、Claude Codeがそのまま読み込むファイルではない。コマンド起動の `command` / `args` は似ているが、HTTP接続では演習側はURLだけなのに対し、Claude Code側はHTTPの種類の指定が必要。
