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

## 要求事項
- プログラムは設定ファイルを引数として受け取るか、またはデフォルトのパスを使用しなければなりません。  
- 他のWebサーバーを`execve`で実行してはなりません。  
- サーバーは決してブロックしてはならず、必要に応じてクライアントを適切に切断（バウンス）できるようにする必要があります。  
- クライアントとサーバー間のすべての[I/O操作](https://github.com/kurrrru/ideal-broccoli/wiki/I%EF%BC%8FO%E6%93%8D%E4%BD%9C)（`listen`を含む）に対して、1つの [poll()](https://github.com/kurrrru/ideal-broccoli/wiki/poll())（または同等のもの）のみを使用し、[ノンブロッキング](https://github.com/kurrrru/ideal-broccoli/wiki/%E3%83%96%E3%83%AD%E3%83%83%E3%82%AD%E3%83%B3%E3%82%B0%E3%83%BB%E3%83%8E%E3%83%B3%E3%83%96%E3%83%AD%E3%83%83%E3%82%AD%E3%83%B3%E3%82%B0)で動作しなければなりません。  
- `poll()`（または同等のもの）は、読み取り（read）と書き込み（write）の両方を同時にチェックしなければなりません。  
- `poll()`（または同等のもの）を経由せずに、`read`または`write`操作を実行してはなりません。
- `read`または`write`操作の後に、`errno`の値をチェックすることは厳密に禁止されています。 
- 設定ファイルの読み込みには `poll()`（または同等のもの）を使用する必要はありません。
- FD_SET, FD_CLR, FD_ISSET, FD_ZERO のような[マクロ](https://github.com/kurrrru/ideal-broccoli/wiki/%E3%83%9E%E3%82%AF%E3%83%AD)や `#define` はすべて使用できます。これらの動作や仕組みを理解することは非常に有用です。  
- サーバーへのリクエストが永遠にハング（応答なしの状態）することがあってはなりません。
- サーバーは、任意のWebブラウザと互換性を持たなければなりません。
- NGINX は HTTP/1.1 に準拠しているものとみなし、ヘッダーやレスポンスの挙動を比較する基準として使用される可能性があります。
- HTTPレスポンスのステータスコードは正確でなければなりません。
- エラーページが提供されていない場合、サーバーはデフォルトのエラーページを持つ必要があります。
- CGI（例: PHP、Python など）以外の目的で `fork` を使用してはなりません。
- 完全な静的ウェブサイトを提供できなければなりません。
- クライアントがファイルをアップロードできるようにしなければなりません。
- 少なくとも `GET`、`POST`、`DELETE` の各HTTPメソッドに対応する必要があります。
- サーバーの負荷テストを実施し、常に稼働し続けることを保証しなければなりません。
- サーバーは、複数のポートを`listen`できる必要があります。（詳細は設定ファイルを参照）

## 注意事項
- ノンブロッキングファイルディスクリプタの使用について    
`poll()`（または同等のもの）を使用せずに `read`/`recv` や `write`/`send` を実行することは技術的には可能です。  
その場合、サーバーはブロッキングしませんが、より多くのシステムリソースを消費することになります。  
したがって、`poll()`（または同等のもの）を使用せずに `read`/`recv` または `write`/`send` を実行した場合、評価されません。
- MacOS における`write()` の動作と[fcntl()](https://github.com/kurrrru/ideal-broccoli/wiki/fcntl()) の使用  
MacOS は、他の Unix 系 OS とは異なる方法で `write()` を実装しているため、`fcntl()` の使用が許可されています。  
ただし、他の Unix 系 OS と同様の動作を実現するために、ファイルディスクリプタはノンブロッキングモードで使用しなければなりません。
- `fcntl()` の使用制限  
`F_SETFL`,`O_NONBLOCK`, `FD_CLOEXEC`以外のフラグの使用は禁止されています。

## 設定ファイル
- 各`server`の ポートとホストを選択できるようにする。  
- `server_names` を設定するか否かを選択できるようにする。  
- `host:port` ごとに最初に定義されたサーバーが、その `host:port` のデフォルトサーバーとなる（つまり、他のサーバーに属さないすべてのリクエストに応答する）。  
- デフォルトのエラーページを設定できるようにする。  
- クライアントボディのサイズ制限を設定できるようにする。  
- ルート（routes）を、以下の1つまたは複数のルール/設定を用いて設定できるようにする（ルート設定に正規表現は使用しない）：  
  - ルートで受け入れる、HTTPメソッドのリストを定義する。  
  - HTTPリダイレクションを定義する。  
  - ファイルの検索元となるディレクトリまたはファイルを定義する。  
    - 例: URL `/kapouet` が `/tmp/www` にルートされている場合、URL `/kapouet/pouic/toto/pouet` は `/tmp/www/pouic/toto/pouet` にマッピングされる。  
  - ディレクトリリスティングのオン/オフを設定できるようにする。  
  - リクエストがディレクトリの場合のデフォルトファイルを設定できるようにする。  
  - 特定のファイル拡張子（例: `.php`）に基づいて [CGI](https://github.com/kurrrru/ideal-broccoli/wiki/CGI) を実行できるようにする。  
  - POST および GET メソッドで動作するようにする。
  - アップロードされたファイルを受け付け、保存場所を設定できるようにする。   
- CGI を直接呼び出すことはないため、`PATH_INFO` にはフルパスを使用してください。
- チャンク転送されたリクエストの場合、サーバーはチャンクの解除（unchunk）を行う必要があります。
  - CGI は、EOF（ファイルの終端）をリクエストボディの終わりとして認識します。  
  - CGI から `content_length` が返されない場合、EOFが返されたデータの終端となります。  
- プログラムは、リクエストされたファイルを第一引数として CGI を呼び出す必要があります。
- CGI は、相対パスでのファイルアクセスが正しく行えるよう、適切なディレクトリで実行される必要があります。
- サーバーは、少なくとも1種類の CGI（例: `php-CGI` や `Python` など）を動作させる必要があります。
 