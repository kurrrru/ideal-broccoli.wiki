```mermaid
sequenceDiagram
    participant Client as クライアント (ブラウザ)
    participant Server as Web サーバー
    participant Poll as poll() で I/O 監視
    participant CGI as CGI プロセス (PHP, Pythonなど)
    
    Client->>Server: 1. HTTP リクエスト送信 (例: GET /index.html)
    Server->>Poll: 2. poll() でソケットの状態を監視
    Poll-->>Server: 3. 読み書き可能なソケットを検出
    Server->>Server: 4. リクエスト解析 (HTTP メソッド, パス, ヘッダー)
    
    alt 静的ファイルリクエスト
        Server->>Server: 5A. ファイルを読み込んでレスポンス作成
    else CGI リクエスト
        Server->>CGI: 5B. CGI スクリプトを実行
        CGI-->>Server: 6B. CGI の出力を受け取る
    end

    Server->>Client: 7. HTTP レスポンス送信
    Server->>Poll: 8. poll() に戻り、新しいリクエストを待機
```