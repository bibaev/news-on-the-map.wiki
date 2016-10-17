Приложение можно разделить на 2 сервера: **DataServer**, **SearchServer**

DataServer (сервер весьма условно, скорее часть, которая отвечает за подготовку данных)
* кроулеры, 
* сырые новости, 
* геокодер, 
* новости с геокодом, 
* классификатор, 
* новости после классификации (готовые новости)

SearchServer - backend для сайта 
* информация о предпочтениях пользователей 
* обработка поисковых запросов и запросы к elastic 
* elastic

## DataServer
DataServer хранит в себе sql базу данных с таблицами 
* RawNews (сюда попадают новости от кроулеров)
* GeoNews (новости с геопозицией)
* News    (готовые новости с геоданными и категорией)

Описание таблиц 
* RawNews 
```
id: int primary key,
text: text extracted from article,
date: date when article was published
source_url: url of article source
article_url: url of article itself
```
* GeoNews 
``` 
id: int primary key, 
news_id: int foreign key, 
coord: point --see (https://www.postgresql.org/docs/current/static/datatype-geometric.html#AEN6923)
```
* News
```
id: int primary key, 
geo_id: int foreign key,
date: date,
url: String,
category: int
```

Кроулер и классификатор работают с данными удобным для них способом

## SearchServer
SearchServer хранит информацию о пользователях и их предпочтениях

Users
```
id: int,
token: text?
```

Preferences
```
id: int
user_id: int
news_id: int
news_category: int // чтобы не лезть в эластик за категорией 
```

###  API SearchServer

`GET /query?string=user_query&...`
```
string: String - поисковая строка
upper_left: point
bottom_right: point
from_date: date
to: date
```

`PUT /preferences`
```
user_token: String
news_id: id новости
```