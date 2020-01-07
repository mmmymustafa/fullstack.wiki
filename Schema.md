
# `Users`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `username`      | string      |   not null, unique, indexed |
| `email`      | string      |   not null, unique, indexed |
| `password_digest` | string      |    not null |
| `session_token`     | string      |   not null, unique, indexed |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

# `Artists`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `name`      | string      | not null, indexed |
| `about` | text      | optional |
| `nickname`      | string      | optional, indexed |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

# `Albums`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `title`      | string      | not null, indexed |
| `artist_id`      | integer      | not null, indexed |
| `about` | text      | optional |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

# `Tracks`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `title`      | string      | not null, indexed |
| `artist_id`      | integer      | not null, indexed |
| `album_id`      | integer      | not null, indexed |
| `about` | text      | optional |
| `lyrics` | text      | not null |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

# `Album_Comments`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      | not null, indexed |
| `album_id`      | integer      | not null, indexed |
| `body` | text   | not null |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

# `Song_Comments`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      | not null, indexed |
| `track_id`      | integer      | not null, indexed |
| `body` | text   | not null |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

# `Annotations`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      | not null, indexed |
| `track_id`      | integer      | not null, indexed |
| `body` | text   | not null |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

# `Annotation_Upvotes`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      | not null, indexed |
| `annotation_id`      | integer      | not null, indexed |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

# `Song_Comments_Upvotes`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      | not null, indexed |
| `song_comment_id`      | integer      | not null, indexed |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

# `Album_Comments_Upvotes`
| Column Name        | Data Type           | Details  |
| ------------- |:-------------:| -----:|
| `id`      | integer | not null, primary key |
| `user_id`      | integer      | not null, indexed |
| `album_comment_id`      | integer      | not null, indexed |
| `created_at`     | datetime      |   not null |
| `updated_at`     | datetime      |   not null |

--- More to be added to schema: info ---