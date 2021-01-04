# Users
|column name   |data type   |details         |
|--------------|------------|----------------|
|id            |INTEGER     |not null, PK    |
|username      |VARCHAR(50) |not null, unique|
|email         |VARCHAR(255)|not null, unique|
|hashedPassword|BINARY      |not null        |
|createdAt     |DATE        |not null        |
|updatedAt     |DATE        |not null        |
* unique index on `username`
* unique index on `email`
* Sequelize `hasMany` `Posts`, `Reviews`, and `Likes` association

# Post Types
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | INTEGER     |not null, PK              |
|type          | VARCHAR(50)  |not null, unique          |
* Sequelize `hasMany` `Posts` association

# Posts
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | INTEGER     |not null, PK              |
|userId        | INTEGER     |not null, FK (Users)      |
|postTypeId    | INTEGER     |not null, FK (PostTypes) |
|title         | VARCHAR(255) |                          |
* Sequelize `belongsTo` `PostTypes` and `Users` association
* Sequelize `hasMany` `PostContent`, `PostTypes`, `Reviews`, and `Likes` association


# Post Contents
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | INTEGER     |not null, PK              |
|postId        | INTEGER     |not null, FK (Posts)      |
|description   | TEXT        |                          |
|src           | TEXT        |                          |
* Sequelize `belongsTo` `Posts` association

# Likes
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | INTEGER     |not null, PK              |
|postId        | INTEGER     |not null, FK (Posts)      |
|userId        | INTEGER     |not null, FK (Users)      |
|likeStatus    | BOOLEAN     |                          |
* Sequelize `belongsTo` `Posts`, and `Users` association


# Reviews
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | INTEGER     |not null, PK              |
|userId        | INTEGER     |not null, FK (Users)      |
|postId        | INTEGER     |not null, FK (Post Types) |
|review        | TEXT        |                          |
* Sequelize `belongsTo` `Posts` and `Users` association