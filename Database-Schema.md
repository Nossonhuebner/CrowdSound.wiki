## `users`
| User / Artist        | Data type           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer| | not null, primary key
| `email / username`      | string      |   not null, indexed, unique |
| `password digest`| string     |    not null |
| `session token`| string      |    not null, indexed, unique |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |
* Note: all users are artists

| follows        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `follower_id`    | integer    |    not null indexed, foreign key |
| `followee_id` | integer    |    not null indexed, foreign key |

* index on `[:follower_id, :followed_id], unique: true`

## `albums`
| albums       | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id `    | integer | not null, primary key|
| `title`   | string      |   not null , indexed |
| `artist_id` | integer  |  not null, indexed, foreign key  |
| `release_date` | datetime | not null |
| `created at`| datetime      |   not null  |
| `updated at`| datetime      |   not null  |

|  album reposts        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key|
| `album_id`    | integer    |    not null indexed, foreign key |
| `user_id` | integer    |    not null indexed, foreign key |

* index on `[:album_id, :artist_id], unique: true`


## `tracks`
| tracks        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `title`    | string      |   not null |
| `track_url`| string     | not null |
| `artist_id` | integer    |    not null indexed, foreign key |
| `album_id` | integer    |    |
| `genre_id`| id     |  |
| `description`| string     |  |
| `plays`| integer     |  |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |

|  genre       | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `name`     | string | not null, primary key|

|  track reposts        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `track_id`    | integer    |    not null indexed, foreign key |
| `user_id` | integer    |    not null indexed, foreign key |

| likes        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `track_id`    | integer    |    not null indexed, foreign key |
| `user_id` | integer    |    not null indexed, foreign key |

* index on `[:track_id, :artist_id], unique: true`


## comments
| comments        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `body`    | text      |   not null |
| `user_id` | integer    |    not null indexed, foreign key |
| `track_id` | integer    |   not null, indexed, foreign key  |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |

