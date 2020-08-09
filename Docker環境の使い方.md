## 初期設定
```
cp .env.example .env
docker-compose build --no-cache
```

## Docker環境起動
```
docker-compose up -d
```
`localhost:3000`に行くと画面が表示される  

## Docker環境終了
```
docker-compose down
```

## ビルド周り

### linter使う
```
docker-compose exec node npm run lint
```

### 開発ビルド
```
docker-compose exec node npm run dev
```

### 開発ビルド(watch)
```
docker-compose exec node npm run watch
```

### 本番ビルド
```
docker-compose exec node npm run prod
```
