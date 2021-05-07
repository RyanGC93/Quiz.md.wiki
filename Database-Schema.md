
## `Users` 

| Column name | data type | details |
| --- | --- | --- |
| `id` | integer | not null, primary key |
| `username` | varchar(40) | not null |
| `email` | varchar(255)| not null |
| `hashed_password` | varchar(255)| not null |


### Associations
- `User` hasMany `QuestionsRepo` via `QuestionsRepo.owner_d`

## `QuestionsRepos`
| Column Name                     | Data Type            | Details              |
| ------------------------------- | -------------------- | -------------------- |
| **id**                          | **serial**           | **PK**, not null     |  
| owner_id                    | integer                 |        **FK** not null               |
| name                         | varchar(250)              |         not null             |
| subcategory                       | varchar(250)         |          |
| type                         | varchar(250)              |      |

### Associations
- `QuestionsRepo` hasMany `Question` via `Questions.repo_id`
- `owner_id` references (belongs to) `Users.id`



## `Questions`
| Column Name                     | Data Type             | Details             |
| ------------------------------- | --------------------  |-------------------- |  
| **id**                          | **serial**            | **PK**, not null    |
| repo_id                          | integer               | **FK**, not null    |
| question                          | text               |  not null    |
| answer                         | text         | not null            |

### Associations
- `repo_id` references (belongs to) `QuestionsRepo.id`

<!-- ## Schema Diagram -->
<!-- ![](https://i.imgur.com/uYFvgyl.png) -->
