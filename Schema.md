### Users
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| email  | string  |  not null, indexed, unique |
| name | string  |  not null, indexed|
| password_digest  |  string | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

### Posts
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| title| string| not null  |
| body| text| not null  |
| author_id| integer|  not null, indexed, foreign key|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* author_id references users


### Sections
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| title| string| not null  |
| body| text| not null  |
| author_id| integer|  not null, indexed, foreign key|
| post_id| integer|  not null, indexed, foreign key|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* author_id references users
* post_id references the post the section is tied to 

### Comments
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| body| string  | not null  |
| author_id| integer|  not null, indexed, foreign key|
| post_id| integer|  not null, indexed, foreign key|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* author_id references users

### Votes
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| user_id| integer|  not null, indexed, foreign key|
| post_id| integer|  not null, indexed, foreign key|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* index on [:post_id, :user_id], unique: true 



