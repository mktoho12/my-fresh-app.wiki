## 乾燥機1

電源情報取得
```
curl https://em-dryer.deno.dev/72363820c4dd5703cd72
```

電源ON
```
curl --request POST \
  --url https://em-dryer.deno.dev/ \
  --header 'Content-Type: application/json' \
  --data '{
	"deviceId": "72363820c4dd5703cd72",
	"code": "switch_1",
	"value": true
}'
```

電源OFF
```
curl --request POST \
  --url https://em-dryer.deno.dev/ \
  --header 'Content-Type: application/json' \
  --data '{
	"deviceId": "72363820c4dd5703cd72",
	"code": "switch_1",
	"value": false
}'
```

3分後に電源切り替え（ONだったらOFFになる。OFFだったらONになるみたい）
```
curl --request POST \
  --url https://em-dryer.deno.dev/ \
  --header 'Content-Type: application/json' \
  --data '{
	"deviceId": "72363820c4dd5703cd72",
	"code": "countdown_1",
	"value": 180
}'
```


## 乾燥機2

電源情報取得
```
curl https://em-dryer.deno.dev/72363820c4dd5707cd6a
```

電源ON
```
curl --request POST \
  --url https://em-dryer.deno.dev/ \
  --header 'Content-Type: application/json' \
  --data '{
	"deviceId": "72363820c4dd5707cd6a",
	"code": "switch_1",
	"value": true
}'
```

電源OFF
```
curl --request POST \
  --url https://em-dryer.deno.dev/ \
  --header 'Content-Type: application/json' \
  --data '{
	"deviceId": "72363820c4dd5707cd6a",
	"code": "switch_1",
	"value": false
}'
```

3分後に電源切り替え
```
curl --request POST \
  --url https://em-dryer.deno.dev/ \
  --header 'Content-Type: application/json' \
  --data '{
	"deviceId": "72363820c4dd5707cd6a",
	"code": "countdown_1",
	"value": 180
}'
```
