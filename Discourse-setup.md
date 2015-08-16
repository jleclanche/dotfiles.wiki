- Docker
- Nginx

Wants to be in /var/discourse

Change expose to:
```yaml
expose:
  - "9995:80"
  - "9996:443"
  - "2222:22"
```

Email: Set up on mandrill