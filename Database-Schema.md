LINK: https://dbdiagram.io/d/6143c498825b5b0146062085

![The Guild - Database schema](https://github.com/lytravis/express-project-The-Guild/blob/d4e78d80d0ad46e924a00e8d82a562bcd6151054/the-guild-database-schema.png)


# `Users`
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | integer       | not null, primary key |
| firstName      | varchar(50)   | not null              |
| lastName       | varchar(50)   | not null              |
| email          | varchar(50)   | not null, unique      |
| hashedPassword | string.binary | not null              |
| createdAt      | datetime      | not null              |
| updatedAt      | datetime      | not null              |

# `Games`
| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | not null, primary key |
| title       | varchar(50) | not null              |
| image       | varchar(280)| not null              |
| userId      | integer     | not null, foreign key |
| genreId     | integer     | not null, foreign key |
| description | text        | not null              |
| createdAt   | datetime    | not null              |
| updatedAt   | datetime    | not null              |
* `userId` references `Users` table
* `genreId` references `Genres` table


# `GameShelves`
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| shelfName   | varchar(50 | not null              |
| userId      | integer    | not null, foreign key |
| createdAt   | datetime   | not null              |
| updatedAt   | datetime   | not null              |
* `userId` references `Users` table

# `GamesGamesShelves`
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| gameShelvesId  | integer   | not null, foreign key |
| gameId         | integer   | not null, foreign key |
| createdAt      | datetime  | not null              |
| updatedAt      | datetime  | not null              |
* `gameShelvesId` references `GameShelves` table
* `gameId` references `Games` table

# `Reviews`
| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| userId      | integer      | not null, foreign key |
| gameId      | integer      | not null, foreign key |
| rating      | numeric(2,1) | not null              |
| content     | text         | not null              |
| createdAt   | datetime     | not null              |
| updatedAt   | datetime     | not null              |
* `userId` references `Users` table
* `gameId` references `Games` table

# `Genres`
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| name        | varchar(50)| not null              |
| createdAt   | datetime   | not null              |
| updatedAt   | datetime   | not null              |
