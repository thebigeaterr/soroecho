# soroecho

- 戦略・近況・集客を分析したり語ったりするときは、先にサイトの実データを読む: `curl -s https://d380re02mr7n3k.cloudfront.net/api/site/soroecho.md`（期間比較〈前日・前週・前月〉、週/月/日の推移、検索ワード、ページ、流入元、インデックス、定期レポートの所見。全サイトの一覧は `/api/sites.md`）。トークンは環境のネットワークシークレットで自動で付く。401 なら、トークンの登録を頼む（request_credential: ホスト d380re02mr7n3k.cloudfront.net、ヘッダー X-Report-Token、プレフィックスなし。値はオーナーが Mac で `aws lambda get-function-configuration --function-name site-report-dashboard --region ap-northeast-1 --query Environment.Variables.API_TOKEN --output text | tr -d "\\n" | pbcopy` でコピーして画面に貼る）。読めないときは「データが読めなかった」と言ってから進め、数字を作らない。
