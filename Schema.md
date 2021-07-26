# Postgres Database Schema
## `users`
| column name     	| data type 	| details                   	|
|-----------------	|-----------	|---------------------------	|
| `id`           	| integer   	| not null, primary key     	|
| `email`           	| string    	| not null, indexed, unique 	|
| `employer`    	| boolean    	| not null                  	|
| `password_digest` 	| string    	| not null                  	|
| `session_token`   	| string    	| not null, indexed, unique 	|
| `created_at`      	| datetime  	| not null                  	|
| `updated_at`      	| datetime  	| not null                  	|
* index on `email, unique: true` (figure out account_type and unique email conflict)
* index on `session_token, unique: true`
## `jobs`
| column name  	| data type 	| details               	|
|--------------	|-----------	|-----------------------	|
| `id`         	| integer   	| not null, primary key 	|
| `title`      	| string    	| not null              	|
| `company`    	| string  	| not null, indexed             |
| `employer_id` | integer   	| not null, indexed, foreign key|
| `applicant_id`| integer   	| foreign key                   |
| `description` | text      	| not null              	|
| `apply_url`	| string    	|                       	|
| `featured`   	| boolean    	| not null                      |
| `location`   	| string    	| not null              	|
| `remote_ok`   | boolean   	| not null              	|
| `salary`    	| string    	|                       	|
| `tenure`      | string    	| not null              	|
| `role`       	| string    	| not null              	|
| `tech`       	| string    	| array                      	|
| `industry`    | string    	|                       	|
| `company_size`| integer   	|                       	|
| `created_at  	| datetime  	| not null                      |
* `employer_id` and `applicant_id` references `users`
* index on `employer_id`, `company`
* `tech` is an array of languages/tools required for the role