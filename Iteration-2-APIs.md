![3riv1y](uploads/255e5e77db5fea0c5a0c536e4d6c8d17/3riv1y.jpg)


<h2>1. Login</h2>

```
curl --header "Content-Type: application/json" \
  --request POST \
  --data '{"email":"mail@gmail.com","password":"123456"}' \
  http://127.0.0.1:3000/api/login
```