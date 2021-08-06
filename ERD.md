![](https://user-images.githubusercontent.com/40158029/127250441-a9628b6b-35d7-4705-8443-15368efddfe3.png)

```
user
-
id int PK
access_token varchar
name varchar unique
avatar_url varchar


category
-
id int PK
user_id int FK >- user.id
name varchar
color varchar

payment
-
id int PK
user_id int FK >- user.id
name varchar

cash_history
-
id int PK
category_id int FK >- category.id
user_id int FK >- user.id
payment_id int FK >- payment.id
price int
type enum
content varchar
created_at datetime
```