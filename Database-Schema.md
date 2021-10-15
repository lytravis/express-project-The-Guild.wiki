LINK: https://dbdiagram.io/d/6143c498825b5b0146062085

![The Guild - Database schema](https://github.com/lytravis/express-project-The-Guild/blob/384aa4a94cc04ff9869fa2e34cb952e793074463/the-guild-schema.png)


# `Users`
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | integer       | not null, primary key |
| firstName      | varchar(50)    | not null              |
| lastName       | varchar(50)    | not null              |
| email          | varchar(50)    | not null              |
| hashedPassword | string.binary | not null              |
| created_at     | datetime      | not null              |
| updated_at     | datetime      | not null              |

# `Games`
| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | not null, primary key |
| title       | varchar(50)  | not null              |
| image       | varchar(280) | not null              |
| userId      | integer     | not null, foreign key |
| genreId     | integer     | not null, foreign key |
| description | text        | not null              |
| created_at  | datetime    | not null              |
| updated_at  | datetime    | not null              |
* `userId` references `Users` table
* `genreId` references `Genres` table


# `Game_shelves`
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| shelfName   | varchar(50) | not null              |
| userId      | integer    | not null, foreign key |
| created_at  | datetime   | not null              |
| updated_at  | datetime   | not null              |
* `userId` references `Users` table

# `Games_games_shelves`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| game_shelvesId | integer   | not null, foreign key |
| gameId         | integer   | not null, foreign key |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |
* `game_shelvesId` references `Game_shelves` table
* `gameId` references `Games` table

# `Reviews`
| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| userId      | integer      | not null, foreign key |
| gameId      | integer      | not null, foreign key |
| rating      | numeric(2,1) | not null              |
| content     | text         | not null              |
| created_at  | datetime     | not null              |
| updated_at  | datetime     | not null              |
* `userId` references `Users` table
* `gameId` references `Games` table

# `Genres`
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| name        | varchar(50) | not null              |
| created_at  | datetime   | not null              |
| updated_at  | datetime   | not null              |
