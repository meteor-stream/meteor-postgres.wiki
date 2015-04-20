Welcome to Meteor-Postgres. This document provides a brief introduction to Meteor-Postgres. 

**Create a SQL Collection**

In a JS file that's loaded on the client and the server, instantiate your SQL collections.

    var connectionString = 'postgres://username:password@localhost/database';
    tasks = new SQL.Collection('tasks', connectionString);
    usernames = new SQL.Collection('usernames', connectionString);

Next, build your tables. 

    var taskTable = {
      id: ['$number'],
      text: ['$string', '$notnull'],
      checked: ['$bool'],
      usersid: ['$number']
    };
    tasks.createTable(taskTable);

    var usernamesTable = {
      id: ['$number'],
      name: ['$string', '$notnull']
    };
    usernames.createTable(usernamesTable);

**Select Data**

    var uTasks = tasks.select('tasks.id', 'tasks.text', 'tasks.checked', 'tasks.createdat', 'usernames.name')
                      .join(['OUTER JOIN'], ['usernamesid'], [['usernames', ['id']]])
                      .where("usernames.name = ?", newUser)
                      .limit(100)
                      .fetch();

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

    tasks.remove()
    .where("id = ?", this.id)
    .save();

All database method chains must end with fetch or save.

**Publishing for reactive data**

    // Must be run on the server
    // Publish defines what data you want to be reactive. Your publish statement should look 
    // similar to the data the client selects. 
    tasks.publish('tasks', function(){
      return tasks.select('tasks.id as id', 'tasks.text', 'tasks.checked', 'tasks.createdat', 'usernames.id as usernamesid', 'usernames.name')
                  .join(['INNER JOIN'], ["usernamesid"], [["usernames", 'id']])
    });

**Creating tables on the Server**

See [Detailed Database Methods](https://github.com/meteor-stream/meteor-postgres/wiki/Database-Methods) for more info. 