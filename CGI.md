## CGIとは
CGI（Common Gateway Interface） とは、Web サーバーがクライアント（ブラウザなど）からのリクエストを受け取り、外部プログラムを実行して、その出力を Web ページとして返す仕組みのことです。  
静的な HTML ページとは異なり、動的にコンテンツを生成するための仕組み です。

## CGI の仕組み
1. クライアント（ブラウザなど）がリクエストを送信  
   - 例: `http://example.com/script.php`

2. Web サーバーがリクエストを受け取り、CGI スクリプトを実行  
   - 例: `/var/www/cgi-bin/script.php` を実行

3. CGI プログラムが処理を行い、結果を HTML 形式で出力

4. Web サーバーがその結果をクライアントに返す

```mermaid
sequenceDiagram
    participant Client as クライアント (ブラウザ)
    participant Server as Web サーバー
    participant CGI as CGI スクリプト

    Client->>Server: 1. HTTP リクエスト (例: GET /script.php)
    Server->>CGI: 2. CGI スクリプトを実行 (例: /var/www/cgi-bin/script.php)
    CGI->>CGI: 3. リクエストを処理し、HTML を生成
    CGI->>Server: 4. HTML レスポンスを返す
    Server->>Client: 5. クライアントに HTML を送信
```