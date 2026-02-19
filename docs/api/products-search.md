# Products — Search

**Назначение:** поиск товаров по запросу (текст, фильтры, пагинация).

**Базовый URL:** `https://main.nointerest.ru`

---

## Endpoint

```
POST /api/products/search
```

Метод только **POST**. Тело запроса — JSON.

---

## Запрос

### Тело запроса (POST), JSON

| Поле       | Тип    | Описание                              |
| ---------- | ------ | ------------------------------------- |
| `filters`  | object | Параметры фильтрации (см. ниже).      |
| `paginate` | object | Пагинация: `page`, `pp_items`.        |

#### Объект `filters`

| Поле                                                                                    | Тип    | Описание                              |
| --------------------------------------------------------------------------------------- | ------ | ------------------------------------- |
| `id`                                                                                    | number | Идентификатор (опционально).          |
| `categories`                                                                            | array  | Массив идентификаторов категорий.     |
| `subscription_exists`                                                                   | string | Признак подписки.                     |
| `id_in`                                                                                 | string | Список id через разделитель.          |
| `is_related_for`                                                                        | string | Связанный товар.                      |
| `product_group`                                                                         | array  | Группа товаров.                       |
| `search_string`                                                                         | string | Поисковая строка (текст запроса).     |
| `price_from`                                                                            | string | Минимальная цена.                     |
| `price_to`                                                                              | string | Максимальная цена.                    |
| `price_currency`                                                                        | string | Код валюты.                           |
| `product_owner`                                                                         | array  | Владелец товара (id).                 |
| `product_owner_name`                                                                    | string | Имя владельца.                        |
| `product_manufacture`                                                                   | array  | Производитель.                        |
| `avg_raiting_from`                                                                      | string | Рейтинг от.                           |
| `avg_raiting_to`                                                                        | string | Рейтинг до.                           |
| `c_aprooved_feedbacks_from`                                                             | string | Кол-во отзывов от.                    |
| `c_aprooved_feedbacks_to`                                                               | string | Кол-во отзывов до.                    |
| `price_discount_from`                                                                   | string | Скидка от.                            |
| `price_discount_to`                                                                     | string | Скидка до.                            |
| `weight_search_by`                                                                      | string | Единица веса для поиска.              |
| `weight_from`                                                                           | string | Вес от.                               |
| `weight_to`                                                                             | string | Вес до.                               |
| `length_search_by`                                                                      | string | Единица длины для поиска.             |
| `length_from`                                                                           | string | Длина от.                             |
| `length_to`                                                                             | string | Длина до.                             |
| `width_from`                                                                            | string | Ширина от.                            |
| `width_to`                                                                              | string | Ширина до.                            |
| `height_from`                                                                           | string | Высота от.                            |
| `height_to`                                                                             | string | Высота до.                            |
| `owner_rating_from`                                                                     | string | Рейтинг продавца от.                  |
| `show_whishlist`                                                                        | string | Показывать избранное.                 |
| `only_featured`                                                                         | string | Только избранные.                     |
| `only_new`                                                                              | string | Только новинки.                       |
| `with_discount`                                                                         | string | Со скидкой.                           |
| `is_good_for_promo`                                                                     | string | Участвует в акции.                    |
| `from_modal`                                                                            | string | Вызов из модального окна.             |
| `ordering`                                                                              | string | Сортировка.                           |
| `variant_25`, `variant_24`, `variant_13`, `variant_1`, `variant_4`, `variant_3`         | array  | Фильтры по вариантам (массивы id).    |

#### Объект `paginate`

| Поле       | Тип    | Описание                          |
| ---------- | ------ | --------------------------------- |
| `page`     | number | Номер страницы (начиная с 1).     |
| `pp_items` | number | Количество товаров на странице.   |

### Пример тела запроса

```json
{
  "filters": {
    "id": 1,
    "categories": [],
    "subscription_exists": "",
    "id_in": "",
    "is_related_for": "",
    "product_group": [],
    "search_string": "",
    "price_from": "",
    "price_to": "",
    "price_currency": "",
    "product_owner": [],
    "product_owner_name": "",
    "product_manufacture": [],
    "avg_raiting_from": "",
    "avg_raiting_to": "",
    "c_aprooved_feedbacks_from": "",
    "c_aprooved_feedbacks_to": "",
    "price_discount_from": "",
    "price_discount_to": "",
    "weight_search_by": "",
    "weight_from": "",
    "weight_to": "",
    "length_search_by": "",
    "length_from": "",
    "length_to": "",
    "width_from": "",
    "width_to": "",
    "height_from": "",
    "height_to": "",
    "owner_rating_from": "",
    "show_whishlist": "",
    "only_featured": "",
    "only_new": "",
    "with_discount": "",
    "is_good_for_promo": "",
    "from_modal": "",
    "ordering": "",
    "variant_25": [],
    "variant_24": [],
    "variant_13": [],
    "variant_1": [],
    "variant_4": [],
    "variant_3": []
  },
  "paginate": {
    "page": 1,
    "pp_items": 15
  }
}
```

### Пример запроса (cURL)

```bash
curl -X POST "https://main.nointerest.ru/api/products/search" \
  -H "Content-Type: application/json" \
  -H "Accept: application/json" \
  -d '{"filters":{"search_string":"чай","categories":[],"product_group":[],"product_owner":[],"product_manufacture":[],"variant_25":[],"variant_24":[],"variant_13":[],"variant_1":[],"variant_4":[],"variant_3":[]},"paginate":{"page":1,"pp_items":15}}'
```

---

## Ответ

### Успешный ответ (200 OK)

**Заголовки:** `Content-Type: application/json`

**Корневая структура тела ответа:**

| Поле               | Тип          | Описание                                              |
| ------------------ | ------------ | ----------------------------------------------------- |
| `form_errors`      | object/null  | Ошибки валидации формы (если есть).                   |
| `success_message`  | string       | Сообщение об успехе (например, `"Success"`).          |
| `page_data`        | object       | Данные страницы: фильтры, товары, пагинация (см. ниже)|
| `exc_stack`        | string       | Стек исключения (отладка).                            |
| `debug`            | array        | Отладочная информация.                                |
| `user_groups`      | string       | Группы пользователя.                                  |
| `user_perms`       | string       | Права пользователя.                                   |
| `spent`            | number       | Время выполнения (сек).                               |
| `locale`           | string       | Локаль (например, `"ru"`).                            |
| `url_name`         | string       | Имя маршрута (например, `"products_search"`).         |

#### Объект `page_data`

| Поле       | Тип    | Описание                                                                                                                                 |
| ---------- | ------ | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `min_max`  | object | Минимальные и максимальные значения по полям (цена, вес, длина, ширина, высота) в разных единицах измерения. Ключи — id единицы, значения — `transform_value` и `real_value`. |
| `variants` | object | Данные по вариантам товаров.                                                                                                             |
| `selects`  | object | Списки для селектов: `manufacture`, `sellers`, `categories`, `measures` (min/max по единицам), `discounts`, `raiting_above_45`.          |
| `products` | object | Результаты поиска и пагинация (см. ниже).                                                                                                |

#### Объект `page_data.products`

| Поле    | Тип    | Описание                          |
| ------- | ------ | --------------------------------- |
| `data`  | array  | Массив найденных товаров (превью).|
| `rpag`  | object | Данные пагинации (см. ниже).      |

#### Объект `page_data.products.rpag`

| Поле                  | Тип          | Описание                               |
| --------------------- | ------------ | -------------------------------------- |
| `has_next`            | boolean      | Есть следующая страница.               |
| `has_previous`        | boolean      | Есть предыдущая страница.              |
| `has_other_pages`     | boolean      | Есть другие страницы.                  |
| `next_page_number`    | number/null  | Номер следующей страницы.              |
| `previous_page_number`| number/null  | Номер предыдущей страницы.             |
| `start_index`         | number       | Индекс первого элемента на странице.   |
| `end_index`           | number       | Индекс последнего элемента на странице.|
| `page`                | number       | Текущая страница.                      |
| `total_count`         | number       | Общее количество найденных товаров.    |
| `selected_count`      | number       | Количество выбранных.                  |
| `pages`               | number       | Всего страниц.                         |

#### Структура `min_max` и `selects.measures`

Для полей вида `min_price`, `max_price`, `min_weight`, `max_weight`, `min_length`, `max_length`, `min_width`, `max_width`, `min_height`, `max_height` значение — объект, ключи которого — id единицы измерения (1, 2, 3, …), значение — объект с полями:

| Поле               | Тип    | Описание                              |
| ------------------ | ------ | ------------------------------------- |
| `transform_value`  | number | Значение в отображаемых единицах.     |
| `real_value`       | number | Исходное значение.                    |

### Пример ответа (200 OK)

```json
{
  "form_errors": null,
  "success_message": "Success",
  "page_data": {
    "min_max": {
      "max_price": {
        "1": { "transform_value": 26934.0, "real_value": 26934.0 },
        "2": { "transform_value": 2289390.0, "real_value": 2289390.0 },
        "3": { "transform_value": 80802.0, "real_value": 80802.0 }
      },
      "min_price": {
        "1": { "transform_value": 0.91, "real_value": 0.909 },
        "2": { "transform_value": 77.27, "real_value": 77.265 },
        "3": { "transform_value": 2.73, "real_value": 2.727 }
      }
    },
    "variants": {},
    "selects": {
      "manufacture": [],
      "sellers": [],
      "categories": [],
      "measures": {},
      "discounts": { "any": 0 },
      "raiting_above_45": 0
    },
    "products": {
      "data": [],
      "rpag": {
        "has_next": false,
        "has_previous": false,
        "has_other_pages": false,
        "next_page_number": null,
        "previous_page_number": null,
        "start_index": 0,
        "end_index": 0,
        "page": 1,
        "total_count": 295,
        "selected_count": 0,
        "pages": 1
      }
    }
  },
  "exc_stack": "",
  "debug": [],
  "user_groups": "",
  "user_perms": "",
  "spent": 0.38,
  "locale": "ru",
  "url_name": "products_search"
}
```

Список товаров возвращается в `page_data.products.data`. Общее количество и пагинация — в `page_data.products.rpag` (`total_count`, `page`, `pages` и т.д.).

### Ошибки

| Код    | Описание                                          |
| ------ | ------------------------------------------------- |
| `400`  | Невалидные параметры запроса.                      |
| `401`  | Требуется авторизация (если endpoint защищён).     |
| `500`  | Внутренняя ошибка сервера.                         |

При ошибках валидации в ответе заполнен `form_errors` с информацией.