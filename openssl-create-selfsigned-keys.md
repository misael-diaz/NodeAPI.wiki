used the following command to generate the selfsigned keys

```sh
openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout selfsigned.key -out selfsigned.crt
```

this stackoverflow [post](https://stackoverflow.com/questions/11744975/enabling-https-on-express-js/52007971#52007971)  led me to this solution