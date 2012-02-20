ディレクトリ構造

シンプルさがEvoのいいところだけど、整理にはなってないから使い込むとつらい。以下のような構成を検討

## トップレベル
* /core/ - 現在のmanager/includes/ディレクトリ相当を想定。ドキュメントルート外への移動も可
* /manager/ - 管理画面関係
* /assets/ - coreの働きを補うplugins・snippets・modulesなどを管理
* /content/ - images・mediaなど
* /temp/ cache・backupなど。ドキュメントルート外への移動も可

その他

* docs
* export
* files
* import
* js
* site
* templates

上記ディレクトリの扱いを検討中。siteディレクトリはEtomiteから引き継いでるだけなので廃止してもいい