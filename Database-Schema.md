# Infinote Schema

## `users`
| column name               | data type     | details                       |
| ------------------------- |---------------| ------------------------------|
| `id`                      | integer       | not null, primary key         |
| `username`                | string        | not null, indexed, unique     |
| `password_digest`         | string        | not null                      |
| `session_token`           | string        | not null, indexed, unique     |

## `notes`
| column name               | data type     | details                       |
| ------------------------- |---------------| ------------------------------|
| `id`                      | integer       | not null, primary key         |
| `title`                   | string        | not null                      |
| `body`                    | string        | optional                      |
| `notebook_id`             | integer       | not null, foreign key (references notebooks), indexed             |

## `notebooks`
| column name               | data type     | details                       |
| ------------------------- |---------------| ------------------------------|
| `id`                      | integer       | not null, primary key         |
| `title`                   | string        | not null                      |
| `user_id`                 | integer       | not null, foreign key (references users), indexed             |

## `tags`
| column name               | data type     | details                       |
| ------------------------- |---------------| ------------------------------|
| `id`                      | integer       | not null, primary key         |
| `name`                    | string        | not null                      |

## `taggings`
| column name               | data type     | details                       |
| ------------------------- |---------------| ------------------------------|
| `id`                      | integer       | not null, primary key         |
| `note_id`                 | integer       | not null, foreign key (references notes), indexed, part of a unique combination index with tag_id             |
| `tag_id`                  | integer       | not null, foreign key (references tags), indexed, part of a unique combination index with note_id             |