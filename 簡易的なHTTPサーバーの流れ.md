```mermaid
sequenceDiagram
    participant Client as クライアント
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

```mermaid
graph TD;
    A[サーバー起動] --> B["ソケット作成(socket())"]
    B --> C["ソケットにアドレスをバインド(bind())"]
    C --> D["クライアントの接続を待機(listen())"]
    D --> E["接続があれば受付(accept())"]
    E --> F["poll()で I/O を監視"]
    F -->|リクエスト受信| G[リクエスト解析]
    
    G -->|静的ファイルリクエスト| H[ファイルを開いて送信]
    G -->|CGI リクエスト| I[CGI プロセスをフォークして実行]
    
    H --> J[HTTP レスポンスを作成]
    I --> K[CGI 出力を取得してレスポンス作成]
    
    J --> L[レスポンスをクライアントへ送信]
    K --> L
    
    L --> M[keep-alive の場合は接続維持]
    M -->|接続維持| F
    M -->|切断| N["接続を閉じる(close())"]
    
    N --> O["poll()に戻り次のリクエストを待機"]
```