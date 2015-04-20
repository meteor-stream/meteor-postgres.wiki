Welcome to Meteor-Postgres. This document provides a brief introduction to Meteor-Postgres. 

**Create a SQL Collection**

In a JS file that's loaded on the client and the server, instantiate your SQL collections.

    var connectionString = 'postgres://username:password@localhost/database';
    Tasks = new SQL.Collection('tasks', connectionString);
    Usernames = new SQL.Collection('usernames', connectionString);

Next, build your tables. 

    var taskTable = {
      id: ['$number'],
      text: ['$string', '$notnull'],
      checked: ['$bool'],
      usersid: ['$number']
    };
    tasks.createTable(taskTable);

    var usersTable = {
      id: ['$number'],
      name: ['$string', '$notnull']
    };
    users.createTable(usersTable);

The createTable function includes save. 

**Insert Data**

Insert data as an object of field-value pairs. 

    tasks.insert({
      text:text,
      checked:false,
      usersid: user
    })
    .save();

**Update Data**

Update data as an object of field-value pairs. 

    tasks.update({
      id: this.id, 
      "checked": !this.checked
    })
    .where("id = ?", this.id)
    .save();

**Remove Data**

    tasks.remove().where("id = ?", this.id).save();

All database method chains must end with fetch or save.

See [Detailed Database Methods](https://github.com/meteor-stream/meteor-postgres/wiki/Database-Methods) for more info. 