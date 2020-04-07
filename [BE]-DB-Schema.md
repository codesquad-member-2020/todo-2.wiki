

DB : Todo

Table : Board

| Column Name | Data Type                         | Etc  |
| ----------- | --------------------------------- | ---- |
| id          | BIGINT PRIMARY KEY AUTO_INCREMENT |      |
| title       | VARCHAR(64)                       |      |



Table : Category

| Column Name  | Data Type                         | Etc  |
| ------------ | --------------------------------- | ---- |
| id           | BIGINT PRIMARY KEY AUTO_INCREMENT |      |
| title        | VARCHAR(64)                       |      |
| board        | BIGINT REFERENCES board(id)       |      |
| board_key    | INT                               |      |


Table : Card

| Column Name  | Data Type                         | Etc  |
| ------------ | --------------------------------- | ---- |
| id           | BIGINT PRIMARY KEY AUTO_INCREMENT |      |
| user_name    | VARCHAR(20)                       | 1    |
| title        | VARCHAR(64)                       |      |
| content      | VARCHAR(500)                      |      |
| category     | BIGINT REFERENCES category(id)    |      |
| is_deleted      | BOOLEAN                           |      |
| time_created | DATETIME                          |      |



Table : History

| Column Name  | Data Type                               | Etc  |
| ------------ | --------------------------------------- | ---- |
| id           | BIGINT PRIMARY KEY AUTO_INCREMENT       |      |
| user_name    | VARCHAR(20)                             |      |
| category     | BIGINT REFERENCES category(id)          |      |
| card         | VARCHAR(64)                             |      |
| src_column   | VARCHAR(64)                             |      |
| dst_column   | VARCHAR(64)                             |      |
| action       | ENUM('add', 'remove', 'update', 'move') |      |
| time_created | DATETIME                                |      |



Table : User

| Column Name | Data Type                         | Etc  |
| ----------- | --------------------------------- | ---- |
| id          | BIGINT PRIMARY KEY AUTO_INCREMENT |      |
| name        | VARCHAR(20)                       |      |

