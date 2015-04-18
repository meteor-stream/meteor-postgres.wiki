Welcome to Meteor-Postgres. This document provides a brief introduction to Meteor-Postgres. 

**Create a SQL Collection**

In a JS file that's loaded on the client and the server, instantiate your SQL collections.

    Tasks = new SQL.Collection('tasks', connectionString);
    Users = new SQL.Collection('users', connectionString);

Next, build your tables. 

    var taskTable = {
      id: ['$number'],
      text: ['$string', '$notnull'],
      checked: ['$bool'],
      users1id: ['$number']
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
      users1id: user
    })
    .save();

**Update Data**

    tasks.update({
      id: this.id, 
      "checked": !this.checked
    })
    .where("id = ?", this.id)
    .save();

**Remove Data**

    tasks.remove().where("id = ?", this.id).save();

