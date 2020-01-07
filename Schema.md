
# `Users`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `username`      | string      |   not null, unique, indexed |
| `password_digest` | string      |    not null |
| `session_token`     | string      |   not null, unique, indexed |


# `Artists`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `name`      | string      | not null, indexed |
| `about` | text      | optional |
| `picture_url`     | string      | not null |
| `nickname`      | string      | optional, indexed |

# `Albums`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `title`      | string      | not null, indexed |
| `artist_id`      | integer      | not null, indexed |
| `about` | text      | optional |
| `cover_img_url`     | string    | not null |

# `Songs`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `title`      | string      | not null, indexed |
| `artist_id`      | integer      | not null, indexed |
| `album_id`      | integer      | not null, indexed |
| `about` | text      | optional |
| `lyrics` | text      | not null |
| `music_video_url`     | string    | optional |
| `audio_sample_url`     | string    | optional |

# `Album_Comments`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      | not null, indexed |
| `album_id`      | integer      | not null, indexed |
| `body` | text   | not null |

# `Song_Comments`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      | not null, indexed |
| `song_id`      | integer      | not null, indexed |
| `body` | text   | not null |

# `Annotations`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      | not null, indexed |
| `song_id`      | integer      | not null, indexed |
| `body` | text   | not null |

--- More to be added to schema: info ---