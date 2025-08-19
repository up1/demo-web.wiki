# Workshop


## 1. Working with Nexus for NPM
* Start nexus server and login with admin user
```
docker exec -it nexus bash
cat /opt/sonatype/sonatype-work/nexus3/admin.password
```  

* Create repository with npm proxy
* Config NPM to use proxy
```
npm config set registry http://x.x.x.x:8081/repository/npm-proxy
```

