## Database Schema

### User Schema

| Field    | Data Type | Required |
| -------- | --------- | -------- |
| first_name    | String    | true     |
| last_name    | String    | true     |
| username | String    | true     |
| email    | String    | true     |
| password | String    | true     |
| password2   | String    | true     |

### Question Schema

| Field  | Data Type | Required |
| ------ | --------- | -------- |
| title | String     | true     |
| description   | String    | true     |
| date_posted |DateTime| false    |
| no_of_answers | Integer    | false     |
| no_of_upvotes | Integer    | false     |
| author | Foreign Key     | false     |

### Answer Schema

| Field  | Data Type | Required |
| ------ | --------- | -------- |
| question |Foreign Key| false     |
| answer_text   |String| true     |
| date_posted |DateTime| false    |
| no_of_upvotes | Integer    | false|
| no_of_Downvotes | Integer    | false |
| author | Foreign Key     | false  |

### Profile Schema

| Field  | Data Type | Required |
| ------ | --------- | -------- |
| user |Foreign Key| false |
| profile_img  |Image| false|

User Table is related to Question, Answer, Profile Table through a foreign key relationship. If a user is deleted from the User Table, then all respective related Questions, Answers and Profile Pictures are also deleted.

Question Table is related to Answer Table through a foreign key relationship. If a question is deleted from the question Table, then all respective related Answers are also deleted from the Answer Table.