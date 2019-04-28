1. Создаём папку проекта в удобном месте

2. Входим в папку cd workdir и набираем 
npm init 

СОЗДАНИЕ СЕРВЕРА
-----------------------
3. Устанавливаем в папку 
npm install express --save

3. Создаём сервер в директории создаём файл index.js
и подключаем в нём express и запускаем слушатель

4. запускаем сервер в ноду 
node index

или 
5. устанавливаем нодемон
npm install -g nodemon
проверяем наличие 
nodemon -v 

6. запускаем нодемон 
nodemon index
=======================

СОЗДАНИЕ БАЗЫ 
--------------------------
Устанавливаем Mongoose 
npm install mongoose --save

Скачиваем и устанавливаем базу MongoDB
Заходим в папку с базой данных в папку bin и запускаем 
./mongod
=========================

8. Затем заускаем ещё раз nodemon в папке проекта сервера

9. Устанавливаем body-parser

УСТАНОВКА REACT CLIENT
------------------------
10. В папке с проектом запускаем
npx create-react-app client

11. Устанавливаем пакеты REDUX и REACT
npm install redux --save
npm install react-redux --save
npm install redux-thunk --save

npm install redux-devtools-extension --save

12. В файле package.json прописываем 
после browserlist 
"proxy": "http://localhost:5000" (если порт 5000)

Запуск МонгоДБ с 32 битной машины
./mongod --storageEngine=mmapv1 --dbpath c:/MongoDB/bin
