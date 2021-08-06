<img width="681" alt="스크린샷 2021-08-06 오전 10 16 14" src="https://user-images.githubusercontent.com/40158029/128441241-01443300-b268-4b51-9aa9-b459236ca623.png">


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