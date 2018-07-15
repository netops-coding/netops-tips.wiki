Welcome to NetOpsCoding and the netops-tips wiki!

NetOpsCodingのSlack Teamには [こちら](https://docs.google.com/forms/d/1PxKlivU7cpjp_unEGyUmjWIzXUv_k6EkeVo-uWv07gY/viewform) から申し込みできます。

過去のイベント
- [NetOpsCoding#5 × ネットワークプログラマビリティ勉強会#13](https://network-programmability.connpass.com/event/67156/)
- [NetOpsCoding#4](https://atnd.org/events/82204)
- [NetOpsCoding#3](https://atnd.org/events/78025)
- [NetOpsCoding#2](https://atnd.org/events/74772)
- [NetOpsCoding#1](https://atnd.org/events/70253)
- [NetOpsCoding Advent Calendar 2016](http://qiita.com/advent-calendar/2016/netopscoding)
- [NetOpsCoding Advent Calendar 2015](http://qiita.com/advent-calendar/2015/netopscoding)

# 可視化ツール
- [RRDtool](http://oss.oetiker.ch/rrdtool/index.en.html)
- [Sensu](https://github.com/sensu/sensu)
- [MRTG](http://oss.oetiker.ch/mrtg/index.en.html)
- [Cacti](http://www.cacti.net/)
- [Prometheus](https://github.com/prometheus)
- [Grafana](http://grafana.org/)
- 参考
  - [Monitoring Intelligence Microsoft北島さん発表資料](http://www.slideshare.net/netopscoding/monitoring-intelligence)
  - [ネットワークメトリクスを視覚化してみた（collectd + Graphite + Grafana）](http://qiita.com/kooshin/items/cbab9dd3fc7b1f4eed81)
    - collectd, Graphite, Grafanaを利用した例
  - [GrafanaとInfluxDBでネットワークリソースの視覚化](http://qiita.com/kooshin/items/a770c6df33fe2ffb2d0b)
    - Grafana, InfluxDBを利用した例

--
* データの収集, 蓄積(DB), 描画は疎結合にしておくべき?
 * そこらへんMRTG, Cactiはどうなっている？

# 手順書作成ツール
## Excel + マクロ
## Template Engineで手順書を自動生成
  - 参考
    - [Network Engineer のためのTemplate Engine活用術](http://qiita.com/taijijiji/items/3d9d113c056a4488c32e)
      - Python + Jinja2の例
    - [ネットワークエンジニアのためのテンプレートエンジン（Ruby/ERB版）] (http://qiita.com/kooshin/items/19ad6c60b0a93b220e98)
      - Ruby + ERBの例

# ルータ設定ツール
## SSH/Telnetツールを使ったルータ設定
 - 参考
  - [rubyのNet::Telnetを使ってみた](http://qiita.com/goto_infamous/items/1774ac43881b37787176)
  - [ソフトウェアからルータにSSH(Exscript)で設定してみる](http://qiita.com/taijijiji/items/351c48a8a77ee56f6e79)
    - Python + Expectの例
  - [PHPでもTelnetがしたい！](http://qiita.com/miyahan/items/bf992e7bbdda818e7a12)
    - PHP + Telnetライブラリの例

## NETCONFを使ったルータ設定
 - 参考
  - [知ったかぶりしない NETCONF](http://codeout.hatenablog.com/entry/2014/10/24/230013)
  - [やってみよう NETCONF](http://codeout.hatenablog.com/entry/2014/10/30/224405)
    - Ruby + Juniper Networks 製の NETCONF client ライブラリ
  - [ソフトウェアからルータにNETCONF(ncclient)で設定してみる](http://qiita.com/taijijiji/items/394d6af5a71834c4e48a)
    - Python + ncclient 

# BGP関連ツール
## BGPデーモン
- [Quagga](https://github.com/opensourcerouting/quagga)
  - C言語
  - 参考
    - [QuaggaでBGP Route Serverを作ってみた](http://qiita.com/taijijiji/items/3cc84660d7648f026159)
    - [VagrantでQuaggaを複数台作ってBGP](http://qiita.com/taijijiji/items/4cdb62317896f5509101)
- [BIRD](https://gitlab.labs.nic.cz/labs/bird/tree/master)
  - C言語
- [GoBGP](https://github.com/osrg/gobgp)
  - Go言語
- [ExaBGP](https://github.com/Exa-Networks/exabgp)
  - Python 
