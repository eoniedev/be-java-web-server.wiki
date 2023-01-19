### 포트 번호에 해당하는 프로세스 아이디 확인 및 킬
```
sudo lsof -i :8080  
sudo kill -9 ${PID} 
```