# 第6回 解答

## 演習

<!-- [tool call] の行は、表示された行をそのまま貼り付けてください。終わらなかった STEP は、空欄のままでかまいません。 -->

- STEP 1 のツールの名前：glossary_search_glossary
- STEP 2 の [tool call]：glossary_search_glossary({'query': '3レベル'})
- STEP 3 の [tool call]： fetch_fetch({'url': 'https://modelcontextprotocol.io/'})
- STEP 4 の [tool call]： aws_aws___search_documentation({'search_phrase': 'Amazon S3 versioning overview'})
- 気づき・疑問：STEP2,3,4と上がっていくにつれて、入力トークン量がだんだんと増加していった。

## 宿題

<!-- 基礎・実装・発展のどれか1つに取り組めば完了です。 -->

- 取り組んだレベル：基礎
- やったこと：演習で使った用語集の MCP サーバーに、（get_lecture_summary）ツールをもう 1 つ公開した。
- 結果：[tool call]   glossary_get_lecture_summary({'lecture': 2})として、設定したツールがきちんと呼ばれ、最適な回答を出力することができた。
- 気づき・疑問：モデルを変更するとツールにたどり着くまでの時間が変わるのか気になった。
