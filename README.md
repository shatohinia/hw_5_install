1. Cкачал публичный ключ разработчиков MongoDB и сохранил его в систему
 - curl -fsSL https://www.mongodb.org/static/pgp/server-7.0.asc | sudo gpg -o /usr/share/keyrings/mongodb-server-7.0.gpg --dearmor
2. Добавил репозиторий
 - echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu $(lsb_release -cs)/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
3. При обновлении списка пакетов увидел что для моей версии ОС 24.04 скорее всего нет сборки пакетов
 - sudo apt update
4. Удалил неработающий файл
 - sudo rm /etc/apt/sources.list.d/mongodb-org-7.0.list
5. Добавил репозиторий от предыдущей работающей версии 22.04 и обновил список пактов(обновились удачно)
 - echo "deb [ arch=amd64,arm64 signed-by=/usr/share/keyrings/mongodb-server-7.0.gpg ] https://repo.mongodb.org/apt/ubuntu jammy/mongodb-org/7.0 multiverse" | sudo tee /etc/apt/sources.list.d/mongodb-org-7.0.list
 - sudo upt update
6. Устанавливил MongoDB,запустил процесс, проверил версию
 - sudo apt install -y mongodb-org
 - sudo systemctl start mongod
 - sudo systemctl enable mongod
 - mongod --version 
