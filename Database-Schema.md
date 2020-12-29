The schema for PostgreSQL using Sequelize ORM

This project has 6 tables: Users, Events, EventsList, MessageBoard, Schedule, Friends

## `Users`

| column name       | data type | details                   |
|:-----------------:|:---------:|:-------------------------:|
| `id`              | integer   | not null, primary key     |
| `username`        | string    | not null, indexed, unique |
| `email`           | string    | not null, indexed, unique |
| `hashedPassword`  | string    | not null                  |
| `createdAt`       | datetime  | not null                  |
| `updatedAt`       | datetime  | not null                  |

- unique index on `username`
- unique index on `email`
- Sequelize `hasMany` `Events` association
- Sequelize `hasMany` `MessageBoard` association
- Sequelize `hasOne` `Schedule` association
  
## `Events`

| column name          | data type | details                        |
|:--------------------:|:---------:|:------------------------------:|
| `id`                 | integer   | not null, primary key          |
| `name`               | string    | not null, indexed, unique      |
| `body`               | string    | not null, indexed              |
| `userId`             | integer   | not null, indexed, foreign key |
| `friendId`           | integer   | not null, indexed, foreign key |
| `startTime`          | timestamp | not null, indexed, foreign key |
| `endTime`            | timestamp | not null, indexed, foreign key |
| `createdAt`          | datetime  | not null                       |
| `updatedAt`          | datetime  | not null                       |

- `userId` references `Users` table id
- index on `userId`
- unique index on `[name, userId]`
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Friends` association
- Sequelize `belongsTo` `Schedule` association

> unique index on `[name, userId]` will only allow an event to be created by the same user once.

## `EventsList`

| column name       | data type | details                       |
|:-----------------:|:---------:|:-----------------------------:|
| `id`              | integer   | not null, primary key         |
| `eventId`         | integer   | not null, foreignKey          |
| `friendId`        | integer   | not null, indexed, foreign key|
| `createdAt`       | datetime  | not null                      |
| `updatedAt`       | datetime  | not null                      |

- unique primary key on `id`
- unique index on `[friendId, userId]`
- foreign key on `eventId` connects to Event table on id
- foreign key on `eventId` connects to Event table on friendId
- Sequelize `belongsTo` `Users` association
 
## `MessageBoard`

| column name       | data type | details                        |
|:-----------------:|:---------:|:------------------------------:|
| `id`              | integer   | not null, primary key          |
| `body`            | string    | not null, indexed, unique      |
| `userId`          | integer   | not null, indexed, foreignKey  |
| `createdAt`       | datetime  | not null                       |
| `updatedAt`       | datetime  | not null                       |

- unique primary key on `id`
- unique index on `[body, userId]`
- foreign key on `userId` connects to Users table on id
- Sequelize `belongsTo` `Users` association 

> unique index on `[body, userId]` will only allow a post to be posted once by the same user.

## `Schedule`

| column name       | data type | details                       |
|:-----------------:|:---------:|:-----------------------------:|
| `id`              | integer   | not null, primary key         |
| `userId`          | integer   | not null, indexed, foreignKey |
| `startTime`       | timestamp | not null, indexed, foreignKey |
| `endTime`         | timestamp | not null, indexed, foreignKey |
| `createdAt`       | datetime  | not null                      |
| `updatedAt`       | datetime  | not null                      |

- unique primary key on `id`
- foreign key on `userId` connects to Users table on id
- unique index on `[scheduleId]`
- Sequelize `belongsTo` `Users` association
- Sequelize `hasMany` `Events` association


## `Friends`

| column name       | data type | details                       |
|:-----------------:|:---------:|:-----------------------------:|
| `id`              | integer   | not null, primary key         |
| `userId`          | integer   | not null, foreignKey          |
| `friendId`        | integer   | not null, foreignKey          |
| `createdAt`       | datetime  | not null                      |
| `updatedAt`       | datetime  | not null                      |

- unique primary key on `id`
- unique index on `[friendId, userId]`
- foreign key on `userId` connects to Users table on id
- foreign key on `friendId` connects to Users table on id
- Sequelize `belongsTo` `Users` association
