# 1. GET /primula/v1/product-category

### Описание метода
Получение списка категорий товаров.

### Входные параметры

#### Header

| Параметр      | Описание                   | Способ передачи | Тип              | Обязательный |
|---------------|----------------------------|-----------------|------------------|--------------|
| Accept        | Тип контента   принимаемый | header          | application/json | Y            |
| Authorization | Токен аутентификации       | header          | Bearer <token>   | Y            |

### Ошибки

| Код | Текст ошибки          | Причина                      |
|-----|-----------------------|------------------------------|
| 401 | UNAUTHORIZED          | Не пройдена аутентификация   |
| 403 | FORBIDDEN             | Пользователю запрещен доступ |
| 500 | INTERNAL_SERVER_ERROR | Внутренняя ошибка сервера    |

### Пример запроса

```
curl --location --request GET 'https://primula/v1/product-category' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer abdfjksdjfh1n42kj31jk234jkwe'
```

### Пример ответа

```
200 
{
    "message": "SUCCESSFUL",
    "categories": [
    {
      "id": 1,
      "name": "Электроника"
    },
    {
      "id": 2,
      "name": "Одежда"
    }
  ]
}
```
```
401
{
    "errorCode": "UNAUTHORIZED",
    "message": "Не пройдена аутентификация"
}
```
```
403 
{
    "errorCode": "FORBIDDEN",
    "message": "Пользователю запрещен доступ"
}
```
```
500
{
    "errorCode": "INTERNAL_SERVER_ERROR",
    "message": "Внутренняя ошибка сервера"
}
```

# 2. GET /pim/v1/product-category

### Описание метода
Получение списка категорий товаров из мастер-системы.

### Входные параметры

#### Header

| Параметр      | Описание                 | Способ передачи | Тип              | Обязательный |
|---------------|--------------------------|-----------------|------------------|--------------|
| Accept        | Тип контента принимаемый | header          | application/json | Y            |
| Authorization | Токен аутентификации     | header          | Bearer <token>   | Y            |

### Ошибки

| Код | Текст ошибки          | Причина                       |
|-----|-----------------------|-------------------------------|
| 401 | UNAUTHORIZED          | Не пройдена аутентификация    |
| 403 | FORBIDDEN             | Пользователю запрещен доступ  |
| 500 | INTERNAL_SERVER_ERROR | Внутренняя ошибка сервера     |

### Пример запроса

```
curl --location --request GET 'https://pim/v1/product-category' \
--header 'Accept: application/json' \
--header 'Authorization: Bearer abdfjksdjfh1n42kj31jk234jkwe'
```

### Пример ответа

```
200 
{
    "message": "SUCCESSFUL",
    "categories": [
    {
      "id": 1,
      "name": "Электроника"
    },
    {
      "id": 2,
      "name": "Одежда"
    }
  ]
}
```
```
401
{
    "errorCode": "UNAUTHORIZED",
    "message": "Не пройдена аутентификация"
}
```
```
403 
{
    "errorCode": "FORBIDDEN",
    "message": "Пользователю запрещен доступ"
}
```
```
500
{
    "errorCode": "INTERNAL_SERVER_ERROR",
    "message": "Внутренняя ошибка сервера"
}
```

# 3. POST /primula/v1/product-category-assignments

### Описание метода
Массовое назначение выбранной категории списку товаров.

### Входные параметры

#### Header

| Параметр          | Описание                 | Способ передачи | Тип              | Обязательный |
|-------------------|--------------------------|-----------------|------------------|--------------|
| Content-Type      | Тип контента             | header          | application/json | Y            |
| Authorization     | Токен аутентификации     | header          | Bearer <token>   | Y            |

#### Body

| Параметр   | Описание          | Способ передачи | Тип              | Обязательный |
|------------|-------------------|-----------------|------------------|--------------|
| categoryId | ID    категории   | body            | integer          | Y            |
| productIds | Список ID товаров | body            | array            | Y            |

### Ошибки

| Код | Текст ошибки          | Причина                             |
|-----|-----------------------|-------------------------------------|
| 400 | BAD_REQUEST           | Не переданы обязательные атрибуты   |
| 401 | UNAUTHORIZED          | Не пройдена аутентификация          |
| 404 | NOT_FOUND             | Изменяемый товар не найден          |
| 403 | FORBIDDEN             | Пользователю запрещен доступ        |
| 500 | INTERNAL_SERVER_ERROR | Внутренняя ошибка сервера           |

### Пример запроса

```
curl --location --request POST 'https://primula/v1/product-category-assignments' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer abdfjksdjfh1n42kj31jk234jkwe' \
--data '{
    "categoryId": 376457834,
    "productIds": [123, 2342, 2352]
}'
```

### Пример ответа

```
200 
{
    "message": "SUCCESSFUL"
}
```
```
400
{
    "errorCode": "BAD_REQUEST",
    "message": "Не переданы обязательные атрибуты"
}
```
```
401
{
    "errorCode": "UNAUTHORIZED",
    "message": "Не пройдена аутентификация"
}
```
```
403 
{
    "errorCode": "FORBIDDEN",
    "message": "Пользователю запрещен доступ"
}
```
```
404
{
    "errorCode": "NOT_FOUND",
    "message": "Изменяемый товар не найден"
}
```
```
500
{
    "errorCode": "INTERNAL_SERVER_ERROR",
    "message": "Внутренняя ошибка сервера"
}
```

# 4. POST /pim/v1/product-category-assignments

### Описание метода
Передача в мастер-систему массового назначения выбранной категории списку товаров.

### Входные параметры

#### Header

| Параметр          | Описание                 | Способ передачи | Тип              | Обязательный |
|-------------------|--------------------------|-----------------|------------------|--------------|
| Content-Type      | Тип контента             | header          | application/json | Y            |
| Authorization     | Токен аутентификации     | header          | Bearer <token>   | Y            |

#### Body

| Параметр   | Описание          | Способ передачи | Тип              | Обязательный |
|------------|-------------------|-----------------|------------------|--------------|
| categoryId | ID    категории   | body            | integer          | Y            |
| productIds | Список ID товаров | body            | array            | Y            |

### Ошибки

| Код | Текст ошибки          | Причина                           |
|-----|-----------------------|-----------------------------------|
| 400 | BAD_REQUEST           | Не переданы обязательные атрибуты |
| 401 | UNAUTHORIZED          | Не пройдена аутентификация        |
| 404 | NOT_FOUND             | Изменяемый товар не найден        |
| 403 | FORBIDDEN             | Пользователю запрещен доступ      |
| 500 | INTERNAL_SERVER_ERROR | Внутренняя ошибка сервера         |

### Пример запроса

```
curl --location --request POST 'https://pim/v1/product-category-assignments' \
--header 'Content-Type: application/json' \
--header 'Authorization: Bearer abdfjksdjfh1n42kj31jk234jkwe' \
--data '{
    "categoryId": 376457834,
    "productIds": [123, 2342, 2352]
}'
```

### Пример ответа

```
200 
{
    "message": "SUCCESSFUL"
}
```
```
400
{
    "errorCode": "BAD_REQUEST",
    "message": "Не переданы обязательные атрибуты"
}
```
```
401
{
    "errorCode": "UNAUTHORIZED",
    "message": "Не пройдена аутентификация"
}
```
```
403 
{
    "errorCode": "FORBIDDEN",
    "message": "Пользователю запрещен доступ"
}
```
```
404
{
    "errorCode": "NOT_FOUND",
    "message": "Изменяемый товар не найден"
}
```
```
500
{
    "errorCode": "INTERNAL_SERVER_ERROR",
    "message": "Внутренняя ошибка сервера"
}
```
