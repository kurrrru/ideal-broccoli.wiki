## NGINXとは
[NGINX](https://nginx.org/en/)とはHTTPWebサーバー、リバースプロキシ、コンテンツキャッシュ、ロードバランサー、TCP/UDPプロキシサーバー、およびメールプロキシサーバーを兼ね備えており、柔軟性と、リソース使用率の低さで高いパフォーマンスを実現する。[オープンソース](https://github.com/nginx/nginx)であり、3億5千万以上のWebサイトと世界の上位10,000のWebサイトの66%以上が使用している。

## NGINXの機能
- Webサーバー(HTTPサーバー)  
リクエストを受け付けリクエストされた文書を探しブラウザーにHTTPを通して送り返す（[参考](https://developer.mozilla.org/ja/docs/Learn_web_development/Howto/Web_mechanics/What_is_a_web_server)）
- リバースプロキシ  
Webサーバーの前にあり、クライアント（Webブラウザーなど）のリクエストをそれらのWebサーバーに転送するサーバー。セキュリティパフォーマンスおよび信頼性を向上させるために実装される。（[参考](https://www.cloudflare.com/ja-jp/learning/cdn/glossary/reverse-proxy/)）
- ロードバランサー  
外部からの通信（トラフィック）を複数のサーバーに分散する（[参考](https://www.ntt.com/bizon/glossary/j-r/load-balancer.html)）
- キャッシュサーバー  
ネットワーク上で頻繁にアクセスされるデータのコピーを保存し、オリジンサーバーに代わってデータの配信の肩代わりをするサーバー（[参考](https://imageflux.sakura.ad.jp/column/cache-server/)）
