[Home](https://github.com/srz2/CSC470/wiki) //
[Project Documents](https://github.com/srz2/CSC470/wiki/Project-Documents) //
[Developers](https://github.com/srz2/CSC470/wiki/Developers) //
[Technical Strategy](https://github.com/srz2/CSC470/wiki/Technical-Strategy) //
[Guides](https://github.com/srz2/CSC470/wiki/Guides) //
[Meeting Notes](https://github.com/srz2/CSC470/wiki/Meeting-Notes) //
[Feature Log] (https://github.com/srz2/CSC470/wiki/Feature-Log)
* * *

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