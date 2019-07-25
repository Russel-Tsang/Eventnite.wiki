## users
| column name     | data type | details                   |
|-----------------|-----------|---------------------------|
| id              | integer   | not null, primary key     |
| email           | string    | not null, indexed, unique |
| fname           | string    | not null                  |
| lname           | string    | not null                  |
| password_digest | string    | not null                  |
| session_token   | string    | not null, indexed, unique |
| created_at      | datetime  | not null                  |
| updated_at      | datetime  | not null                  |

## events
| column Name | data type | details                        |
|-------------|-----------|--------------------------------|
| id          | integer   | not null, primary key          |
| title       | string    | not null                       |
| description | text      | not null                       |
| location    | string    | not null                       |
| category_id | integer   | not null, indexed, foreign key |
| creator_id  | integer   | not null, indexed, foreign key |

## event likes
| column name | date type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| event_id    | integer   | not null, indexed     |

## event follows 
| column name | date type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| event_id    | integer   | not null, indexed     |

## event registrations
| column name | date type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| user_id     | integer   | not null, indexed     |
| event_id    | integer   | not null, indexed     |

## category
| column name | date type | details               |
|-------------|-----------|-----------------------|
| id          | integer   | not null, primary key |
| name        | string    | not null              |