LINK: https://dbdiagram.io/d/6143c498825b5b0146062085

![The Guild - Database schema](https://drive.google.com/file/d/134C1GTAkDXEm_97T9x0kTtt1vUclbJGn/view?usp=sharing)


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

# Games
| column name | data type   | details               |
|-------------|-------------|-----------------------|
| id          | integer     | not null, primary key |
| title       | string(50)  | not null              |
| image       | string(280) | not null              |
| userId      | integer     | not null              |
| genreId     | integer     | not null              |
| description | text        | not null              |
| created_at  | datetime    | not null              |
| updated_at  | datetime    | not null              |

# Game_shelves
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| shelfName   | string(50) | not null              |
| userId      | integer    | not null              |
| created_at  | datetime   | not null              |
| updated_at  | datetime   | not null              |

# Games_games_shelves
| column name    | data type | details               |
|----------------|-----------|-----------------------|
| id             | integer   | not null, primary key |
| game_shelvesId | integer   | not null              |
| gameId         | integer   | not null              |
| created_at     | datetime  | not null              |
| updated_at     | datetime  | not null              |

# Reviews
| column name | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| userId      | integer      | not null              |
| gameId      | integer      | not null              |
| rating      | numeric(2,1) | not null              |
| content     | text         | not null              |
| created_at  | datetime     | not null              |
| updated_at  | datetime     | not null              |

# Genres
| column name | data type  | details               |
|-------------|------------|-----------------------|
| id          | integer    | not null, primary key |
| name        | string(50) | not null              |
| created_at  | datetime   | not null              |
| updated_at  | datetime   | not null              |
