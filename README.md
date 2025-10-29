# MechtaMarket OpenAPI

![PHP Version](https://img.shields.io/badge/php-%3E%3D8.1%20%3C8.5-blue)

Библиотека с готовыми атрибутами для документирования API с помощью [swagger-php](https://github.com/zircote/swagger-php).

## Требования

- PHP >= 8.1 (поддерживается PHP 8.4)
- zircote/swagger-php ^5.5

## Установка

### Через Composer

```bash
composer require mectha-market/open-api
```

### Через Git репозиторий

Добавьте в `composer.json`:

```json
{
    "repositories": [
        {
            "type": "vcs",
            "url": "https://github.com/mechta-market/php-open-api"
        }
    ],
    "require": {
        "mectha-market/open-api": "master"
    }
}
```

Затем выполните:

```bash
composer install
```

## Использование

Импортируйте пространство имен в ваш контроллер:

```php
use MechtaMarket\OpenApi as MOA;
use OpenApi\Attributes as OA;
```

### Примеры использования

#### Простой GET запрос с пагинацией

```php
use MechtaMarket\OpenApi as MOA;
use OpenApi\Attributes as OA;
use Spiral\Router\Annotation\Route;

#[OA\Get(path: '/api/users', tags: ['users'])]
#[OA\QueryParameter(name: 'role_ids', schema: new OA\Schema(type: 'array', items: new OA\Items(type: 'string', format: 'uuid')))]
#[OA\QueryParameter(name: 'statuses', schema: new OA\Schema(type: 'array', items: new OA\Items(type: 'string')))]
#[OA\QueryParameter(name: 'page', schema: new OA\Schema(type: 'integer'))]
#[OA\QueryParameter(name: 'limit', schema: new OA\Schema(type: 'integer'))]
#[MOA\PaginatedResponse(itemsRef: UserResponse::class)]
class UserController
{
    public function list(): array
    {
        // ...
    }
}
```

#### GET запрос с автоматическими параметрами пагинации

```php
use MechtaMarket\OpenApi as MOA;

#[MOA\GetWithPagination(path: '/api/products', tags: ['products'])]
#[MOA\PaginatedResponse(itemsRef: ProductResponse::class)]
class ProductController
{
    public function list(): array
    {
        // Автоматически добавляются параметры: page, pageSize
    }
}
```

#### Использование стандартных ответов

```php
use MechtaMarket\OpenApi as MOA;
use OpenApi\Attributes as OA;

#[OA\Post(path: '/api/orders', tags: ['orders'])]
#[MOA\SuccessfulResponse(content: new OA\JsonContent(ref: OrderResponse::class))]
#[MOA\ValidationErrorResponse]
#[MOA\UnauthorizedResponse]
class OrderController
{
    public function create(): array
    {
        // ...
    }
}
```

#### Операции с одним объектом

```php
use MechtaMarket\OpenApi as MOA;
use OpenApi\Attributes as OA;

#[OA\Get(path: '/api/categories/{id}', tags: ['categories'])]
#[OA\PathParameter(name: 'id', schema: new OA\Schema(type: 'string', format: 'uuid'))]
#[MOA\SuccessfulResponse(content: new OA\JsonContent(ref: CategoryResponse::class))]
#[MOA\NotFoundResponse]
#[MOA\UnauthorizedResponse]
class CategoryController
{
    public function get(string $id): array
    {
        // ...
    }
}
```

## Доступные атрибуты

### HTTP методы

- **`GetWithPagination`** - GET запрос с автоматическими параметрами пагинации (`page`, `pageSize`)

### Ответы (Responses)

- **`SuccessfulResponse`** - 200 OK ответ
- **`PaginatedResponse`** - 200 OK с пагинацией (включает `pagination` и `items`)
- **`ValidationErrorResponse`** - 422 Validation Error
- **`UnauthorizedResponse`** - 401 Unauthorized
- **`NotFoundResponse`** - 404 Not Found
- **`UnexpectedResponse`** - 500 Internal Server Error

### Пример структуры PaginatedResponse

```json
{
  "pagination": {
    "total": 100,
    "perPage": 20,
    "current": 1
  },
  "items": [
    { "id": "...", "name": "..." }
  ]
}
```

Вы можете кастомизировать название поля с элементами:

```php
#[MOA\PaginatedResponse(itemsRef: ProductResponse::class, itemsProperty: 'products')]
```

Результат:

```json
{
  "pagination": { "..." },
  "products": [ "..." ]
}
```
