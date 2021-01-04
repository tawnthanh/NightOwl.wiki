# Users
|column name   |data type  |details         |
|--------------|-----------|----------------|
|id            |integer    |not null, PK    |
|username      |VARCHAR(50) |not null, unique|
|email         |VARCHAR(255)|not null, unique|
|hashedPassword|binary     |not null        |
|createdAt     |date       |not null        |
|updatedAt     |date       |not null        |
* unique index on `username`
* unique index on `email`
* Sequelize `hasMany` `Posts`, `Reviews`, and `Likes` association

# Post Types
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|type          | VARCHAR(50)  |not null, unique          |
* Sequelize `hasMany` `Posts` association

# Posts
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|userId        | integer     |not null, FK (Users)      |
|postTypeId    | integer     |not null, FK (PostTypes) |
|title         | VARCHAR(255) |                          |
* Sequelize `belongsTo` `PostTypes` and `Users` association
* Sequelize `hasMany` `PostContent`, `PostTypes `Reviews`, and `Likes` association


# Post Contents
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|postId        | integer     |not null, FK (Posts)      |
|description   | text        |                          |
|src           | text        |                          |
* Sequelize `belongsTo` `Posts` association

# Likes
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|postId        | integer     |not null, FK (Posts)      |
|userId        | integer     |not null, FK (Users)      |
|likeStatus    | BOOLEAN     |                          |
* Sequelize `belongsTo` `Posts`, and `Users` association


# Reviews
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|userId        | integer     |not null, FK (Users)      |
|postId        | integer     |not null, FK (Post Types) |
|review        | text        |                          |
* Sequelize `belongsTo` `Posts` and `Users` association