# umusen

myusen の lab(試験中)のビルドの置き場。ソースは持たない。

- 今の版の一覧: https://noahbsakane.github.io/myusen/
- ソースと組み方: https://github.com/NoahBSakane/myusen

lab は先行の取り込みを試す版で、動かないことがある。本番の実機には入れない。Releases に、ビルドごとに新しい 3 つを残す。

無保証・自己責任。不具合の報告は myusen の Issue へ。

## 組み方

`Lab` ワークフローを手動で起動すると、myusen の `Build` を呼び出し、`builds/<機種>-<役割>/pins-lab.json` があるビルドを組んで、ここの Releases に置く(入力 `build` で 1 つに絞れる)。

## ライセンス

このリポジトリの内容は MIT([LICENSE](LICENSE))。イメージに入るソフトウェアは、それぞれのライセンスに従う。GPL のソースの SHA と、Qualcomm のバイナリのライセンス文は、各版の Releases にある。
