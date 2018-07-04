| Users        | Data type           | Details  |
| ------------- |:-------------:| -----:|
| id     | integer| | not null, primary key
| username      | string      |   not null, indexed, unique |
| password digest| string     |    not null |
| session token| string      |    not null, indexed, unique |
| created at| datetime      |   not null    |
| updated at| datetime      |   not null  |

| artists      | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| name    | string      |   not null |
| created at| datetime      |   not null    |
| updated at| datetime      |   not null  |

| albums       | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| title    | string      |   not null , indexed |
| artist id | integer  |  not null, indexed, foreign key  |
| created at| datetime      |   not null  |
| updated at| datetime      |   not null  |

| tracks        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| title    | string      |   not null |
| artist id | integer    |    not null indexed, foreign key |
| album id | integer    |   not null, indexed, foreign key  |
| created at| datetime      |   not null    |
| updated at| datetime      |   not null  |

| playlists       | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| title    | string      |   not null , indexed |
| user id | integer    |    not null, indexed, foreign key  |
| created at| datetime      |   not null    |
| updated at| datetime      |   not null  |

| comments        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| body    | text      |   not null |
| user id | integer    |    not null indexed, foreign key |
| track id | integer    |   not null, indexed, foreign key  |
| created at| datetime      |   not null    |
| updated at| datetime      |   not null  |


| song likes        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| track id    | integer    |    not null indexed, foreign key |
| user id | integer    |    not null indexed, foreign key |

| follows        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| follower id    | integer    |    not null indexed, foreign key |
| followed id | integer    |    not null indexed, foreign key |

|  song reposts        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| track id    | integer    |    not null indexed, foreign key |
| user id | integer    |    not null indexed, foreign key |

|  playlist reposts        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| track id    | integer    |    not null indexed, foreign key |
| user id | integer    |    not null indexed, foreign key |

| playlist likes        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| track id    | integer    |    not null indexed, foreign key |
| user id | integer    |    not null indexed, foreign key |

|  album reposts        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| track id    | integer    |    not null indexed, foreign key |
| user id | integer    |    not null indexed, foreign key |

| album likes        | Data type     | Details  |
| ------------- |:-------------:| -----:|
| id     | integer | not null, primary key|
| track id    | integer    |    not null indexed, foreign key |
| user id | integer    |    not null indexed, foreign key |
