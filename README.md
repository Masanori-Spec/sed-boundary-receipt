# SedBoundaryReceipt｜複数ファイルの行区間抽出を変更前に点検

[配布ZIPをダウンロード](./SedBoundaryReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


複数ファイルの業務データから「開始マーカー〜終了マーカー」「各ファイルの冒頭」「終了後N行」などを抽出する GNU sed ワークフロー向け。資料の取り込み方法を連結からファイル別へ変更したり、開始を1行目から仮想0番へ変更したとき、同じデータでも抽出対象の記録IDが変わります。

選んだ抽出ルール×入力ファイル群では旧版の **正確なレコード列** を復元し、それ以外のルール×入力群では新版出力を保護する最少の許可済み設定変更を探します。GNU sed 本体を呼び出し、行のID・マーカー・文字列・ファイルID・ファイル内行番号と順序を照合します。原ファイルを編集しません。

## 1分で試す

Python 3.10+ 標準ライブラリと GNU sed（--sandbox オプション対応）が必要です。検証済みは CPython 3.12.16 / 3.13.5、GNU sed 4.9。追加ライブラリ、アカウント、ネットワーク、料金不要。ZIP展開先で未作成の出力名を使用。

    python sed_boundary_receipt.py audit examples/01-zero-first-line/old.tsv examples/01-zero-first-line/candidate.tsv examples/01-zero-first-line/cases.json examples/01-zero-first-line/controls.json my-receipt.json

    python sed_boundary_receipt.py apply examples/01-zero-first-line/old.tsv examples/01-zero-first-line/candidate.tsv examples/01-zero-first-line/cases.json examples/01-zero-first-line/controls.json my-receipt.json my-repaired.tsv

    python sed_boundary_receipt.py consume my-repaired.tsv examples/01-zero-first-line/cases.json my-extraction.json

    python sed_boundary_receipt.py undo my-repaired.tsv my-receipt.json my-restored.tsv

例01：先頭行自体が終了マーカーの場合、仮想0番からの範囲はその先頭行で終われます。一方、1行目から開始した範囲は次の行以降で終了マーカーを探します。旧版を復元しながら、別の抽出ルールは新版どおりに残す1編集が得られます。

- 02: ファイル別に行番号リセット。連結との違いを戻す。
- 03: 同じ切替は保護対象の末尾抽出も変えるためHOLD。
- 04: ファイル境界をまたいだ範囲の違い。
- 07: 4行目から次の4の倍数（8行目）まで、開始行の4で止まらない。
- 09: 終了番号が開始位置より前なら、その開始行だけを抽出。マーカーは再発火できる。
- 12: 開始/終了を一緒に変更しなければ復元できない。禁止組合せは不成立状態として明示。
- 14: 同じ最少編集数の解が2件。タイブレークも記録。
- 23: 同じルールでも別のファイル群への影響を保護。
- 29: 許可済み10セルを全部変更する必要がある1024状態の例。

## 設定の形式（UTF-8 TSV）

タブ区切り、空行、# から始まる注釈に対応。行順・注釈は保持します。

    scope	stream
    rule	x	zero	marker:end	no
    rule	guard	all	-	no

scope は stream（連結し、番号・範囲状態を引き継ぐ）または separate（実GNU sed -s、各ファイルで番号・範囲状態をリセット）。各 rule は ID、開始アドレス、終了アドレス、反転 yes/no。旧版と新版のルールIDと順序は一致必須。

開始：
- all（全行、終了は - のみ）
- zero（仮想0番、終了は marker:NAME のみ）
- line:N（1〜128）、last（各スコープ末尾）
- marker:NAME（行頭マーカー完全一致）
- step:F:N（0〜128から1〜128周期）

終了：
- -（開始アドレスのみ）
- last、line:N、marker:NAME
- plus:N（0〜128、開始行から相対N行後まで）
- multiple:N（1〜128、開始位置より後の次のNの倍数まで）

反転 yes は該当範囲の補集合。マーカーはデータの先頭列にあるASCII小文字英数字/下線の識別子（先頭英字、最大32文字）で、正規表現そのものは受け付けません。行番号は1始まり、マーカー終了アドレスは通常は開始行の次の行から評価、zero 起点の例外あり。各 rule は独立した print 選択で、任意の加工スクリプトの連鎖ではありません。

## 入力群 cases.json

    [
      {"id":"batch","files":[
        {"id":"file_a","records":[
          {"id":"a","marker":"end","text":"記録A"},
          {"id":"b","marker":"middle","text":"記録B"},
          {"id":"c","marker":"end","text":"記録C"}
        ]},
        {"id":"file_b","records":[]}
      ],"restore":["x"]}
    ]

各ケースにファイルの順序とファイル内の記録順序を指定。レコードのIDはケース内一意、ファイルIDも一意。textは空文字可、改行・タブ等の制御文字なし96文字以下。各ファイルはUTF-8・LF終端の marker/ID/text の3列TSVとして実 sed に渡されます。空ファイル可。ファイル名や実個人情報を意味する必要はありません。restore のルールIDは旧版へ戻す対象、それ以外は候補版を保護します。ケースをまたいで同じルールの意図を区別します。

既にこの3列形式のローカルデータがあるなら capture で一つのケースを作れます（合成ファイル見本同梱）：

    python sed_boundary_receipt.py capture examples/01-zero-first-line/old.tsv batch x my-cases.json f0=examples/01-zero-first-line/input/f0.tsv f1=examples/01-zero-first-line/input/f1.tsv

データは正確な3列・UTF-8・LF終端、空ファイル可。CRLF、最後のLF欠落、複数列内のタブ、ID重複を拒否。file_id=path を入力順に並べ、複数ルールの場合 x,guard のようにカンマで指定。入力ファイルを変更しません。手動で複数ケースをJSON配列へ統合できます。

## 許可済み編集 controls.json

    {"max_edits":2,"edits":[
      {"rule":"x","cell":"start","to":"zero"},
      {"rule":null,"cell":"scope","to":"separate"}
    ]}

候補版の既存のセルだけが対象。rule=null の場合 cell=scope。ルール行は start/end/negate。一つのセルに一つの明示した変更先。0個以上の全部分集合を検査し（最大1024）、無効な開始・終了組合せを除外。対象の旧結果と非対象の候補結果を漏れなく満たす最少編集数、同数なら元TSVの行/列順の索引列の辞書順で決めます。最少数が予算外、または成立不能の場合は HOLD。保護違反状態数、無効状態数、最小解数もレシートに記録。

## 結果と安全な使い方

audit はJSONレシートのみ生成。各 (case,rule) の old / candidate / wanted / result は抽出レコード列。物理位置とIDを保持するので同じ payload の別記録も区別。旧・候補・結果のスコープと範囲アドレス、全状態数、ネイティブ一意照会数等を記録します。READY=0、HOLD=3、入力/対象外/実行/整合性/I/Oエラー=2。

apply は同じ4入力と実GNU sed で全計画を再計算し、レシートのバイト一致を要求。READYのときだけ候補TSVの承認済みセルを新ファイルに置換（注釈、非編集セル、混在LF/CRLF、終端改行有無を保持）。undo は出力SHA-256、元候補のエスクローからの復元、編集セルと再パッチの一致を確認して別ファイルへ元候補を完全復元。consume は単独で実GNU sed による結果を生成。すべて出力先が既存なら拒否し、元ファイルには書き込みません。

制限：最大8ルール、12ケース、各8ファイル、各64記録、全320記録、10編集、入力各128,000 B。ネイティブ単位で最大128ユニークなアドレス組合せ、25秒タイムアウト。実際の sed は C ロケール、--sandbox -n、指定時 -s で固定の安全な選択スクリプトのみ実行。入力から任意のコード・ファイル命令・外部コマンドは実行しません。検査対象は明示した合成/非機密の記録とGNU sedの限定アドレス挙動のみ。任意正規表現、任意 sedプログラム、raw logs、行継続、非LF終端、バイナリ、別sed実装、本番への適用、全データへの普遍保証は対象外。レシートや出力に記録と候補原文が入るので個人情報・秘密・実認証・機密を入力しないでください。ハッシュは整合性照合で、署名・改竄不可能性・障害時のトランザクションは保証しません。

## 検証

219契約425ケース、1,031ケース×ルール、7,457状態（7,120有効/337無効）、52,127有効状態×要求。独立した区間和・補集合オラクルに実GNU sedの5,377一意照会（両パス）と密な5,152照会、別途単独sed 280回が一致。69 READY/150 HOLD、163保護違反状態、30非ゼロ編集復元、6同一文字列列でも記録が異なる事例。2つのPythonで同じ結果。実CLI例36（25 READY/11 HOLD、25完全復元）、97回実consume、200要求、実TSVからcapture 2例（10ファイル）とその実consume、拒否系。詳細は METHODS.md、verification/*.json。他OS/別sed/本番データの有用性は未検証。

MIT License。英語版 README.en.md。
