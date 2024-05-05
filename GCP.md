## Artifact Registryにpushする方法

- https://gktechblog.com/blg101/
- https://qiita.com/yan_yan/items/1f157f4bae5a6b32cdf0

````
🔸これでいい
gcloud auth configure-docker asia-northeast1-docker.pkg.dev

docker build --platform linux/amd64 -t asia-northeast1-docker.pkg.dev/geek-picks-staging/trend-article-crawler/latest -f Dockerfile.trend-article-crawler .

- https://stackoverflow.com/questions/66920645/exec-format-error-when-running-containers-build-with-apple-m1-chip-arm-based


docker push asia-northeast1-docker.pkg.dev/geek-picks-staging/trend-article-crawler/latest


````