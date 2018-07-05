## `users`
| Users        | Data type           | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer| | not null, primary key
| `email / username`      | string      |   not null, indexed, unique |
| `password digest`| string     |    not null |
| `session token`| string      |    not null, indexed, unique |
| `profile_pic_url`| string     |   |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |

## `artists`
| artists      | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `name`    | string      |   not null |
| `image_url`| string     |  |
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
| `image_url`| string     |  |
| `artist_id` | integer  |  not null, indexed, foreign key  |
| `created at`| datetime      |   not null  |
| `updated at`| datetime      |   not null  |

|  album reposts        | Data type     | Details  |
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
| `track_url`| string     | not null |
| `artist_id` | integer    |    not null indexed, foreign key |
| `album_id` | integer    |    |
| `genre`| string     |  |
| `description`| string     |  |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |

|  track reposts        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `track_id`    | integer    |    not null indexed, foreign key |
| `user_id` | integer    |    not null indexed, foreign key |

* index on `[:track_id, :user_id], unique: true`


## comments
| comments        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| `id`     | integer | not null, primary key|
| `body`    | text      |   not null |
| `user_id` | integer    |    not null indexed, foreign key |
| `track_id` | integer    |   not null, indexed, foreign key  |
| `created at`| datetime      |   not null    |
| `updated at`| datetime      |   not null  |

