## Artifact Registryにpushする方法

- https://gktechblog.com/blg101/
- https://qiita.com/yan_yan/items/1f157f4bae5a6b32cdf0

````
🔸これでいい
gcloud auth configure-docker asia-northeast1-docker.pkg.dev

docker build  -t asia-northeast1-docker.pkg.dev/geek-picks-staging/trend-article-crawler/latest -f Dockerfile.trend-article-crawler .


docker push asia-northeast1-docker.pkg.dev/geek-picks-staging/trend-article-crawler/latest


````