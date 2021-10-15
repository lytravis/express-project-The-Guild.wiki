LINK: https://dbdiagram.io/d/6143c498825b5b0146062085

![The Guild - Database schema](https://dbdiagram.io/d/6143c498825b5b0146062085)

# Users
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | integer       | not null, primary key |
| firstName      | string(50)    | not null              |
| lastName       | string(50)    | not null              |
| email          | string(50)    | not null              |
| hashedPassword | string.binary | not null              |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |