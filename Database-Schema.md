# Database Schema

![dbschema](https://i.imgur.com/kN0BYId.png)

## users 
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| username | varchar(50) | NOT NULL | |
| name | varchar(50) | NOT NULL | |
| email | varchar(50) | NOT NULL, UNIQUE | |
| hashedPassword | varchar | NOT NULL | |
| bunny | boolean | NOT NULL | |
| bio | text | NOT NULL | |
| address | varchar(250) | | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
#### Associations
- hasMany `chores`
- hasMany `pricing`
​
## chores
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| name | varchar(50) | NOT NULL | |
| userId | integer | NOT NULL | FK |
| bunnyId | integer | NOT NULL | FK |
| choreId | integer | NOT NULL | FK |
| bunnyComplete | boolean | NOT NULL | |
| userComplete | boolean | NOT NULL | |
| detail | text | NOT NULL | |
| address | varchar(250) | | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
#### Associations
- belongsTo `users`
- belongsTo `chores`
​
## pricing
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| userId | integer | NOT NULL | FK |
| choreId | integer | NOT NULL | FK |
| rate | integer | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
#### Associations
- belongsTo `users`
- belongsTo `choreTypes`
​
## choreTypes
| column name | data type | details | key |
| ----------- | --------- | ------- | --- |
| id | integer | NOT NULL | PK |
| category | varchar(50) | NOT NULL | |
| name | varchar(50) | NOT NULL | |
| description | text | NOT NULL | |
| created_at | timestamp | NOT NULL | |
| updated_at | timestamp | NOT NULL | |
​
#### Associations
- belongsTo `pricing`