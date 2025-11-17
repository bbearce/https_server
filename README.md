Self Signed Key:
```bash
openssl req -new -x509 -keyout server.pem -out server.pem -days 365 -nodes
```

Run Server:
```bash
python3 https_server.py
```
