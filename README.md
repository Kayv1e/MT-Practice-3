Сборка сервера
```
g++ .\receiver.cpp -o receiver.exe -lws2_32 -municode
```

Сборка клиента
```
g++ .\sender.cpp -o sender.exe -lws2_32 -municode -lmswsock
```
