Welcome to the netops-tips wiki!

# 監視ツール
- [RRDtool](http://oss.oetiker.ch/rrdtool/index.en.html)
- [Sensu](https://github.com/sensu/sensu)
- [MRTG](http://oss.oetiker.ch/mrtg/index.en.html)
- [Cacti](http://www.cacti.net/)
- [Prometheus](https://github.com/prometheus)
- [Grafana](http://grafana.org/)

--
* データの収集, 蓄積(DB), 描画は疎結合にしておくべき?
 * そこらへんMRTG, Cactiはどうなっている？

# 手順書作成ツール
- Template Engineでルータコンフィグ/手順書を自動生成
  - 参考
    - [Network Engineer のためのTemplate Engine活用術](http://qiita.com/taijijiji/items/3d9d113c056a4488c32e)
- Excel + マクロ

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
