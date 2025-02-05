## プロジェクトを開始する前に
```
Please read the RFC and do some tests with telnet and NGINX before
starting this project.
Even if you don’t have to implement all the RFC, reading it will help
you develop the required features.
```
RFCを読み、telnetやNGINXを用いたテストを実施してください。  
RFCの全てを実装する必要はありませんが、読むことで必要な機能の開発に役立ちます。
- [RFC](https://github.com/kurrrru/ideal-broccoli/wiki/RFC)
- [telnet](https://github.com/kurrrru/ideal-broccoli/wiki/telnet)
- [NGINX](https://github.com/kurrrru/ideal-broccoli/wiki/NGINX)

## HTTP
HTTP（Hypertext Transfer Protocol）は、分散型で協調的なハイパーメディア情報システム向けのアプリケーションプロトコルです。  
Hypertext（※1）とWorld Wide Web（※2）を促進するために開発されました。  
Webサーバーの主な機能は、ウェブページを保存、処理、そしてクライアントに配信することです。  
クライアントとサーバー間の通信は、HTTPを用いて行われます。  
配信されるページは、ほとんどの場合HTML文書であり、これにはテキストコンテンツに加えて、画像、スタイルシート、スクリプトなどが含まれることがあります。  
高トラフィックなウェブサイトでは、複数のウェブサーバーが使用されることもあります。  
※1 複数の文書テキストを相互に関連付け、結び付ける仕組み（[参考](https://ja.wikipedia.org/wiki/%E3%83%8F%E3%82%A4%E3%83%91%E3%83%BC%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88)）  
※2 インターネットを通じて公開されたウェブページが相互に接続されたシステム（[参考](https://developer.mozilla.org/ja/docs/Glossary/World_Wide_Web)）