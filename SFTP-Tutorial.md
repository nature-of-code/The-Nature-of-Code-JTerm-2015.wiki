(This tutorial was adapted from [Lauren McCarthy's networked media](https://github.com/lmccart/itp-networked-media/wiki/Server-file-organization/_edit).)

In order to complete your first assignment, you'll need to upload your files to your web server.  You'll need an FTP or SFTP ((secure) file transfer protocol) client application (Cyberduck, Fetch, Fugu, WS-FTP). [NYU's ITS group](https://www.nyu.edu/its/software/) has serveral pieces of software available for download for free including various text editors and SFTP clients.  For this class, I would recommend using Cyberduck which you can get for free.

[Download Cyberduck](https://cyberduck.io).

Once you have cyberduck, follow these steps:
1. Select "Open Connection".
2. Change protocol to "SFTP".
   - Server: server address is "netid.imnyuad.comcom"
   - Username: your netid
   - Password: your password I gave you in class (e-mail me if you forget)

![CyberDuck](images/cyberduckconfig.png)

3. Click "connect".
4. If you get a message saying "unknown fingerprint" click "allow" (and select "always").
5. Once connected follow these steps
   - Move into the folder "netid.imnyuad.com"
   - Create a new folder FILE → NEW FOLDER (&#8679;&#8984;N), maybe call it "assignment1"
   - Drag the files for your homework into "week1"

When you are done it should look like:

![homeworkcomplete](images/finishedsftp.png)

You can then go to the URL: http://yournetid.imnyuad.com/assignment1/ to view your homework.  Here is [an example](http://shiffman.imnyuad.com/assignment1/).






# Multiple folders in public

The fastest way to serve multiple projects from your server is just to make folders within your "public" folder (or whatever you named the folder servi points to in the `serveFiles()` command). 

1. Open Cyberduck and open a connection to your server.
2. Right click on the public folder on your server and choose "New Folder...". Name it something like "week1".
3. Drag the other files currently in your public folder into the new week1 folder.
4. Right click on the public folder again, choose "New Folder...", and name this one "week2".
5. Drag the new HTML/CSS/JS files that you have been editing locally for this week into this week2 folder. Your file structure should end up looking something like this.
  ![](https://raw.githubusercontent.com/lmccart/itp-networked-media/master/imgs/filesetup0.png)
6. Now to view your project from week 1, add "/week1" to the end of your address in the browser (right after the port).
  ![](https://raw.githubusercontent.com/lmccart/itp-networked-media/master/imgs/week1path.png)

Note that if you are just changing files within your public folder, you will not need to login to or restart server-exported.js on your server. 

# Multiple projects

Alternatively, you could create a whole separate servi project for each week.

###Organize your files
1. Open Cyberduck and open a connection to your server.
2. Right click somewhere below the files listed and choose "New Folder...". (Or click the dropdown labeled Action on the top bar and choose "New Folder...") Name this folder something like "week1".
3. Drag all the other files and folders on your server into your week1 folder. This should include server.js, server-exported.js, package.json, node_modules/, and public/.
4. Repeat step 2 and name this new folder "week2".
5. Drag all of the files of the current project you're working on locally for this week into week2. This should include server.js, server-exported.js, package.json, node_modules/, and public/. Your file structure should end up looking something like this.
  ![](https://raw.githubusercontent.com/lmccart/itp-networked-media/master/imgs/filesetup1.png)

###Restart your server
1. Log into your droplet through Terminal (SSH).
2. Stop all currently running projects:

  ```
  $ forever stopall
  ```
3. To view the files on your server, type:

  ```
  $ ls
  ```
4. You should see two folders, week1 and week2.
5. Navigate into the folder you'd like to run using `cd +folderName`. For example, type:

  ```
  $ cd week2
  ```
6. Start the project running, type:

  ```
  $ forever start server-exported.js
  ```
7. To view your project, enter your ipaddress:port into the browser as normal.
  
  ![](https://raw.githubusercontent.com/lmccart/itp-networked-media/master/imgs/toplevelpath.png)

###(Optional) Run multiple projects at the same time

By default, servi runs on port 3000 or another open port, but you can specify which port you'd like it to run on. To run multiple projects at the same time, you will need to run them on different ports, and start each one using forever.

1. For each different project on your server, edit the server-exported.js file. If you are using Cyberduck, you can right click on server-exported.js and choose "Edit With" and then choose a program. When you save your changes, they will be automatically uploaded to the server.
2. Right after the line `var app = new servi(true);`, add another line `port(3000);`. 3000 is the port you'd like that project to run on. For a basic serveFiles program, server-exported should look something like this:

  ```javascript
  var servi = require('servi');
  var app = new servi(true);

  port(3000); // change this for each project
  serveFiles("public");

  if (typeof run === 'function') {
    app.defaultRoute(run);
  }
  start();
  ```

3. Make sure the port number is different for each project you want to run on your server. The number is sort of arbitrary, most numbers counting up from 3000 should work. (3001, 3002, 3003, etc)
4. To run all of your projects, you will need to use `cd` to navigate into each folder, and type `forever start server-exported.js` in each. You can use the command `cd..` to navigate back up one folder level.
