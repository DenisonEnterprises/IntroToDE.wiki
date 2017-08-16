Meteor is a framework utilizing Node.js as the backend, MongoDB as the DB, and JS as the frontend. It can be used for both mobile and web apps, but we use it primarily for web apps (but have previously compiled to web apps).

### Getting Started

To get started do the following:

- First, ensure that you have Meteor on your computer.
  - [Install on MacOS/Linux](https://install.meteor.com/)
    - Or run `curl https://install.meteor.com/ | sh` in your terminal (you may have to use `sudo` with this command)
  - [Install on Windows](https://install.meteor.com/windows)

- If you're working in git:
  - move to the directory you want to locally store the webapp in
  - run `git clone https://github.com/DenisonEnterprises/<rep-name-here>.git` to clone this git repo to your current directory
  - once the clone is finished, `cd` into the `<repo-name>` directory
  - continue to the next section
  
- If you're downloading a ZIP file:
  - Go to the repo page and click download zip in the upper right-hand corner.
  - Unzip the file
  - `cd` into the unzipped directory
  - continue to the next section

- Finally...
  - run the command `meteor` in the terminal
  - navigate to the URL given (usually defaults to `http://localhost:3000`)

### Working with Meteor

There are entire online guides dedicated to this, and I'm not going to write my own. Seek out resources, play with the codebase, and ask lots of questions! The codebase isn't the cleanest (that's an understatement...), so it'd be awesome if you even did simple maintenance/clean-up to learn.

### Working with MongoDB

It seems that Caileigh is probably your best resource for this––Bobby's not super familiar with NoSQL DBs (although also not oblivious). Here are some quick commands she suggested (for the snatch project specifically):

* `show collections`
* `db.users.find().pretty()` -- for all users
* `db.users.find({"username": "chmdance"})` -- for finding your account (if know username)
* `db.users.find({"profile.du": "<stuff-to-find>"})` -- for finding your account (if know email)
* `db.emailList.insert({"email": "<email-to-insert>", "id": "<id-to-insert-with>"})` -- add user
* `db.users.remove({"username": "<username-to-remove"})` -- remove user
* `db.users.update({"username":"<user-to-update>"}, {$set: {"profile.cellNumber":"<num-to-set>"}})` -- modify user

* `db.readyOrders.remove({})` -- removes all orders in collection


### Deployment

Wow, you've made a change to a Meteor app (probably the Snatch project)! Congrats! I knew you could do it!

Now you have to push it to prod so the whole world (mostly just Denidoo) can see it. Well, that might seem like a super difficult task, but it isn't because automation makes things super simple for us!

Here's the quick list:
* Create a build of the web app - `meteor build <path-to-put-build> --server snatch-2636.nodechef.com:80 --architecture os.linux.x86_64`
* Log in to NodeChef (get creds from someone who has them)
* Click on Task Manager
* Click on Deployments
* Click on Deployed Apps
* Cluster Actions
* Deploy app code
* Upload the build .tar.gz file you just built
