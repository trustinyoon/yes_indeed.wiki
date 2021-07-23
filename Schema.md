# Postgres Database Schema
## `users`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| id              	| integer   	| not null, primary key     	|
| email           	| string    	| not null, indexed, unique 	|
| account_type    	| string    	| not null                  	|
| password_digest 	| string    	| not null                  	|
| session_token   	| string    	| not null, indexed, unique 	|
| created_at      	| datetime  	| not null                  	|
| updated_at      	| datetime  	| not null                  	|
* index on `email, unique: true` (figure out account_type and unique email conflict)
* index on `session_token, unique: true`
## `jobs`
