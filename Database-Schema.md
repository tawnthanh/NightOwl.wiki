# Users
|column name   |data type  |details         |
|--------------|-----------|----------------|
|id            |integer    |not null, PK    |
|username      |string(50) |not null, unique|
|email         |string(256)|not null, unique|
|hashedPassword|           |not null        |
|createdAt     |date       |not null        |
|updatedAt     |date       |not null        |
* unique index on `username`
* unique index on `email`
* Sequelize `hasMany` `Posts` association
* Sequelize `belongsTo` `Posts`, `Reviews`, and `Likes`

# Posts
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|userId        | integer     |not null, FK (Users)      |
|postTypeId    | integer     |not null, FK (Post Types) |
|title         | string(255) |                          |
* Sequelize `hasMany` `Post Types` and `Users` association
* Sequelize `belongsTo` `Post-Content`, `Reviews`, and `Likes` association

# Reviews
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|userId        | integer     |not null, FK (Users)      |
|postId        | integer     |not null, FK (Post Types) |
|review        | text        |                          |
* Sequelize `hasMany` `Posts` and `Users` association

# Post-Contents
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|postId        | integer     |not null, FK (Posts)      |
|fieldName     | ENUM        |                          |
* Sequelize `hasMany` `Posts`, and `Post Types` association
* Sequelize `belongsToMany` `Post-Types` through `Posts` association

# Post Types
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|type          | string(50)  |not null                  |
* Sequelize `belongsToMany` `Post-Contents` through `Posts` association

# Likes
|column name   | data type   | details                  |
|--------------|-------------|--------------------------|
|id            | integer     |not null, PK              |
|postId        | integer     |not null, FK (Posts)      |
|userId        | integer     |not null, FK (Users)      |
* Sequelize `hasMany` `Posts`, and `Users` association