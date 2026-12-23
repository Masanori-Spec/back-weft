# BackWeft • 試作カードの背紙差し替え表

[配布ZIPをダウンロード](./BackWeft-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


同じ山札に古い印刷と新しい印刷が混ざったとき、裏面の違いから表の役割をどれだけ推測できる？ 自作カードゲームの制作者向けに、枚数表から役割の確率と、共通の背紙に差し替えるカードを求めます。山札全体を一律に覆う前に、プレイテストの目的に合う枚数を比べられます。

English（配布ZIP内: `README.en.md`） · 8枚の検査票（オフラインHTML）（配布ZIP内: `examples/report.html`） · 算定と検証（配布ZIP内: `docs/method.md`）

### 8枚ならどうなる？

合成例は「建築役4・船員4」。葦柄（Reed）には建築役3・船員1、石柄（Stone）には建築役1・船員3がいます。裏面を見ないと建築役は1/2ですが、葦柄のカードなら3/4です。

|使える共通柄|最初の1枚の比率をそろえる|2枚の役割の組の比率もそろえる|
|---|---:|---:|
|新しい霧柄 Fog|4枚（葦柄の建築役2枚、石柄の船員2枚）|8枚|
|既存の葦柄 Reed と同じ柄|2枚（石柄の船員2枚）|4枚|

いずれも元の山札からの差し替え総数。Fog に4枚だけ差し替えると、どの柄から1枚取っても建築役は1/2。それでも葦柄が2枚続けば建築役が2枚とも出る確率は0です（裏面を見ない2枚なら3/14）。1枚の役割比率だけで、複数枚の情報まで隠せたとはいえません。

### 使い方

ZIPを展開して examples/report.html を開くだけで例を読めます。自分の枚数で計算する場合は Python 3.10 以上（追加パッケージ不要）で、展開したフォルダーから次を実行。Windows では python3 の代わりに py -3 を使えます。

~~~sh
python3 cli.py examples/islands.csv --replacement-back Fog
python3 cli.py examples/islands.csv --replacement-back Reed --format json
python3 -X utf8 cli.py examples/islands.csv --replacement-back Fog --format html > report.html
python3 -m unittest discover -s tests -v
~~~

HTMLの書き出し例はUTF-8を保持するシェル向け。Windows PowerShell 5.1など、リダイレクト時に文字コードを変えるシェルでは下記の形式を使用してください（親プロセスがPythonの出力バイトをそのまま保存）。

~~~sh
python3 -c "import subprocess,sys,pathlib; pathlib.Path('report.html').write_bytes(subprocess.check_output([sys.executable,'-X','utf8','cli.py','examples/islands.csv','--replacement-back','Fog','--format','html']))"
~~~

CSVの先頭行は back,role,count。見分けがつく裏面と役割の組ごとに正の枚数を1行ずつ記載し、0枚は省略。ラベルは大文字小文字と文字列が完全一致する場合だけ同じ扱い。代用の背紙が現物で同じに見えると確かめてから、既存柄を指定してください。入力はUTF-8（BOM可）、128 KiBまで、裏面・役割は各16種類まで、1行あたり100万枚まで。

### 使える範囲

対象は、同じ仕様のスリーブと同じ厚みの背紙に統一して試す、よく混ぜた1つの山札です。観察は引く前の最初の1枚または順序の分かる2枚、引いたカードは戻しません。差し替えコストは1枚につき1、使える共通柄は1種類。個々のカード名、傷・透け・厚み・縁、既に公開されたカード、特殊な配り方は対象外。取り分け用の裏面や両面カードは計算に混ぜないでください。現物印刷・シャッフルの実験、実ユーザーの需要調査は行っていません。

比較した公開資料（配布ZIP内: `docs/sources.md`） · [MIT](LICENSE)
