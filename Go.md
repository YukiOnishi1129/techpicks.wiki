## go build

https://zenn.dev/ring_belle/articles/go-basic-install#hello.go%E3%82%92%E3%83%93%E3%83%AB%E3%83%89%E3%81%97%E3%81%A6%E3%81%8B%E3%82%89%E5%AE%9F%E8%A1%8C%E3%81%99%E3%82%8B(go-build)


## docker

- image作成 (docker build)

````
docker build -t [イメージ名] -f [ファイル名] .

docker build -t migrate-seed:latest -f Dockerfile.migrate-seed .
````

- 実行

````
docker run [image名]

docker run migrate-seed 
````
