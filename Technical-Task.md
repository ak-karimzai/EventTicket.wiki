# Описание проекта

Компания по продаже билетов на мероприятия часто страдает от неправильной архитектуры своего сервейса, поэтому было решено избавиться от старой архитектуры и реализовать новый сайт на основе чистой архитектуры.

Основной функционал сайта включает в себя возможности:

### Администраторы могут:
- добавлять, обновлять и удалять категории;
- добавлять, обновлять и удалять мероприятия по категориям;
- добавлять, обновлять и удалять билеты по мероприятиям;
- блокировать аккаунты пользователей.

### Пользователи могут:
- искать билеты по категории и названию;
- добавлять, обновлять и удалять билеты в корзине;
- оформить покупку.

### Техническая часть:
* Язык программирования - Kotlin.
* Хранение данных - PostgreSQL.
* Репозиторий - Github.
* Ведение проекта - Github Projects.

### Архитектура Приложения:

![Untitled Diagram drawio](https://github.com/user-attachments/assets/c5d0fbeb-2a68-4927-9435-98952b172bc6)

### Архитектура Базы Данных

![erdiagram](https://github.com/user-attachments/assets/4391d7ca-3e2d-44a7-9505-0d9118173082)

```sql
Table users {
  id bigint [pk]
  name text [not null]
  email text [not null]
  phone_number text
  username text [not null]
  password text [not null]
  role text [not null]
  joined_at timestamp [not null]
}

Table categories {
  id bigint [pk]
  title text [not null]
  created_by bigint [not null, ref: - users.id]
  created_date timestamp [not null, default: `now()`]
  last_modified_by bigint [not null, ref: - users.id]
  last_modified_date timestamp [not null, default: `now()`]
}

Table events {
  id bigint [pk]
  title text [not null]
  artist text
  data timestamp [not null]
  description text
  category_id bigint [not null, ref: > categories.id]  
  created_by bigint [not null, ref: - users.id]
  created_date timestamp [not null, default: `now()`]
  last_modified_by bigint [not null, ref: - users.id]
  last_modified_date timestamp [not null, default: `now()`]
}

Table tickets {
  id bigint [pk]
  title text [not null]
  description text
  price float8 [not null]
  event_id bigint [not null, ref: > events.id]
    created_by bigint [not null, ref: - users.id]
  created_date timestamp [not null, default: `now()`]
  last_modified_by bigint [not null, ref: - users.id]
  last_modified_date timestamp [not null, default: `now()`]
}

Table orders {
  id bigint [pk]
  user_id bigint [not null, ref: > users.id]
  order_placed timestamp [not null]
  order_paid bool [not null]
}

Table order_items {
  id bigint [pk]
  order_id bigint [not null, ref: > orders.id]
  ticket_id bigint [not null, ref: > tickets.id]
}
```

### Разработчик
---
* Разработчик: Каримзай Халид
* Телеграм: AkKarimzai
* Github: ak-karimzai
* LinkedIn: ak-karimzai