# EC Key-pair
```
openssl ecparam -name prime256v1 -genkey -noout -out key.pem
openssl ec -in key.pem -pubout -out public.pem
```

# EC keys to JWK

```node-jose``` npm package enables conversion of PEM keys to JWK

```
cat key.pem | sudo docker run -i danedmunds/pem-to-jwk:latest
cat public.pem | sudo docker run -i danedmunds/pem-to-jwk:latest
```