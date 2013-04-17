Detach the server:
```bash
rails s -d 
```
Kill a detached server:
```
cat tmp/pids/server.pid
kill -9 [pid]
rm tmp/pids/server.pid
```