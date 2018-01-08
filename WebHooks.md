## Github

```
curl -H "Content-Type: application/json" -X POST -d '{"name":"web","active": true,"events":["issues"],"config":{"url": "http://ee0aae29.ngrok.io/payload","content_type": "json"}}' https://api.github.com/repos/davydovanton/octostar/hooks?access_token=<token>
```