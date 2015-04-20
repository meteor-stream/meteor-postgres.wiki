Welcome to Meteor-Postgres. This document provides a brief introduction to Meteor-Postgres. 

**Create a SQL Collection**

In a JS file that's loaded on the client and the server, instantiate your SQL collections.

    var connectionString = 'postgres://username:password@localhost/database';
    tasks = new SQL.Collection('tasks', connectionString);
    usernames = new SQL.Collection('usernames', connectionString);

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
    return tasks.select('tasks.id as id', 'tasks.text', 'tasks.checked', 'tasks.createdat', 'username.id as usernameid', 'username.name')
       .join(['INNER JOIN'], ["usernameid"], [["username", 'id']])
       .order('createdat DESC')
       .limit(100);

**Creating tables on the client**

This code should be placed so it only runs on the client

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

**Creating tables on the Server**

Tables created on the client are not persistent and will need to be recreated each time the code runs. They will automatically be populated with data from the server-side database, but the first time you run the code you will need to create tables on the server-side database (Postgres). This can be done though interfaces like PGAdmin, and we have created helper functions for convenience. These functions will throw non-breaking errors if they run and the tables already exist. 

    tasks.createTable({text: ['$string'], checked: ["$bool", {$default: false}]}).save();
    usernames.createTable({name: ['$string']}).save();
    tasks.createRelationship('usernames', '$onetomany').save();

See [Detailed Database Methods](https://github.com/meteor-stream/meteor-postgres/wiki/Database-Methods) for more info. 