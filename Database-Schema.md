## `users`
| Users        | Data type           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer| | not null, primary key
| `username`      | string      |   not null, indexed, unique |
| `password digest`| string     |    not null |
| `session token`| string      |    not null, indexed, unique |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |

## `artists`
| artists      | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `name`    | string      |   not null |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |

| follows        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `follower_id`    | integer    |    not null indexed, foreign key |
| `followed_id` | integer    |    not null indexed, foreign key |

* index on `[:follower_id, :followed_id], unique: true`

## `albums`
| albums       | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id `    | integer | not null, primary key|
| `title`   | string      |   not null , indexed |
| `artist_id` | integer  |  not null, indexed, foreign key  |
| `created at`| datetime      |   not null  |
| `updated at`| datetime      |   not null  |

|  album reposts        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key|
| `album_id`    | integer    |    not null indexed, foreign key |
| `user_id` | integer    |    not null indexed, foreign key |

* index on `[:album_id, :user_id], unique: true`

| album likes        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`    | integer | not null, primary key|
| `album_id`    | integer    |    not null indexed, foreign key |
| `user_id` | integer    |    not null indexed, foreign key |

* index on `[:album_id, :user_id], unique: true`

## `tracks`
| tracks        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `title`    | string      |   not null |
| `artist_id` | integer    |    not null indexed, foreign key |
| `album_id` | integer    |   not null, indexed, foreign key  |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |

| track likes        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `track_id`    | integer    |    not null indexed, foreign key |
| `user_id` | integer    |    not null indexed, foreign key |

* index on `[:track_id, :user_id], unique: true`

|  track reposts        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `track_id`    | integer    |    not null indexed, foreign key |
| `user_id` | integer    |    not null indexed, foreign key |

* index on `[:track_id, :user_id], unique: true`

## playlists
| playlists       | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `title`    | string      |   not null |
| `user_id` | integer    |    not null, indexed, foreign key  |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |


|  playlist reposts        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `playlist_id`    | integer    |    not null indexed, foreign key |
| `user_id` | integer    |    not null indexed, foreign key |

* index on `[:playlist_id, :user_id], unique: true`

| playlist likes        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `playlist_id`    | integer    |    not null indexed, foreign key |
| `user_id`| integer    |    not null indexed, foreign key |

* index on `[:playlist_id, :user_id], unique: true`

## comments
| comments        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `body`    | text      |   not null |
| `user_id` | integer    |    not null indexed, foreign key |
| `track_id` | integer    |   not null, indexed, foreign key  |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |

