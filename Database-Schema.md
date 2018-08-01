**App Academy Full Stack Project**

*Flickr Clone Database Schema*
____________________________________

`Users`

| Column Name     | Data Type      | Details       |
| :------------- | :------------- |:------------- |
| id             | Integer        | not null, primary key
| username       | String         | not null, indexed, unique
| email          | String         | not null, indexed, unique
| password_digest| String         | not null
| session_token  | String         | not null, indexed, unique
| created_on      | datetime       | not null
|profile_pic_url | String         | not null


`Photos`

| Column Name    | Data Type      | Details        |
| :------------- | :------------- | :------------- |
| id             | Integer        | not null, primary key
| image_url      | String         | not null, indexed, unique
| owner_id       | Integer        | not null
| album_id       | Integer        | not null
| name           | String         | not null
| description    | String         | not null
| uploaded_on    | datetime       | not null

* `owner_id` references users
* `album_id` refernces albums

`Albums`

| Column Name    | Data Type      | Details        |
| :------------- | :------------- | :------------- |
| id             | Integer        | not null, primary key
| creator_id     | Integer        | not null
| name           | String         | not null, indexed
| description    | String         | not null
| create_on      | datetime       | not null

* `creator_id` references users

`Comments`

| Column Name    | Data Type      | Details        |
| :------------- | :------------- | :------------- |
| id             | Integer        | not null, primary key
| commentor_id   | Integer        | not null
| photo_id       | Integer        | not null
| name           | String         | not null, indexed
| body           | Text           | not null
| create_on      | datetime       | not null

* `commentor_id` references users
* `photo_id` references photos

`Tags`

| Column Name    | Data Type      | Details        |
| :------------- | :------------- | :------------- |
| id             | Integer        | not null, primary key
| user_id        | Integer        | not null, indexed
| photo_id       | Integer        | not null
| tags           | Array?         | not null
| create_on      | datetime       | not null

* `user_id` references users
* `photo_id` references photos
