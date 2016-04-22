Welcome to the netops-tips wiki!

# 監視ツール
- [RRDtool](http://oss.oetiker.ch/rrdtool/index.en.html)
- [Sensu](https://github.com/sensu/sensu)
- [MRTG](http://oss.oetiker.ch/mrtg/index.en.html)
  - good point
  - bad point
    - 合計グラフが作れない
- [Cacti](http://www.cacti.net/)
  - good point
    - グラフ一覧画面が見やすい。
    - 機器多くなった時にツリー表示できるの便利。
  - bad point
    - 合計グラフを作るとき(合計トラフィック出力など)がとても面倒
    - ある時点でのトラフィック値を見たい時は、グラフ縦軸に目を凝らすことになる(クリックするとその時点の値がみれてほしい)
    - 作りが古い。
    - Tempalte設定画面が複雑。
    - Cacti職人が必要。
    - 過去データが時間集約される(RRDファイルの仕様)
- [Prometheus](https://github.com/prometheus)

--
* データの収集, 蓄積(DB), 描画は疎結合にしておくべき?
 * そこらへんMRTG, Cactiはどうなっている？

# 手順書作成ツール
- Python + Jinja2(Template Engine)でテキスト形式で出力
  - good point
  - bad point
    - 自前CLIだと、なかなかみんな使ってくれない
- Excelマクロ
  - good point
    - ITスキルの弱い人でも使ってくれる
  - bad point
    - ファイルが激重。開くたびにうんざり。

# BGP関連ツール
## BGPデーモン
- [Quagga](https://github.com/opensourcerouting/quagga)
  - C言語
- [BIRD](https://gitlab.labs.nic.cz/labs/bird/tree/master)
  - C言語
- [GoBGP](https://github.com/osrg/gobgp)
  - Go言語
- [ExaBGP](https://github.com/Exa-Networks/exabgp)
  - Python 
