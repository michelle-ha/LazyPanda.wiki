### Users
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| username  | string  | not null, indexed, unique  |
| email  | string  |  not null, indexed, unique |
| password_digest  |  string | not null  |
| session_token  | string  | not null, indexed, unique  |
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |

### Posts
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| body| string  | not null  |
| author_id| integer|  not null, indexed, foreign key|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* author_id references users


### Sections
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| body| string  | not null  |
| author_id| integer|  not null, indexed, foreign key|
| post_id| integer|  not null, indexed, foreign key|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* author_id references users
* post_id references the post the section is tied to 

### Votes
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| user_id| integer|  not null, indexed, foreign key|
| post_id| integer|  indexed, foreign key|
| section_id| integer|  indexed, foreign key|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* vote must be on either a post_id OR section_id
* index on [:post_id, :user_id], unique: true 
* index on [:section_id, :user_id], unique: true 

### Comments
| **column name** | **data type**  | **details**  |
|---|---|---|
| id  | integer  | not null, primary key  |
| body| string  | not null  |
| author_id| integer|  not null, indexed, foreign key|
| post_id| integer|  indexed, foreign key|
| section_id| integer|  indexed, foreign key|
| created_at  | datetime  | not null  |
| updated_at  | datetime  | not null  |
* author_id references users
* comment must be on either a post_id OR section_id



