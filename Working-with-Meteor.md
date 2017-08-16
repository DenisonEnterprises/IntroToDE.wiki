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

### Deployment

Wow, you've made a change to a Meteor app (probably the Snatch project)! Congrats! I knew you could do it!

Now you have to push it to prod so the whole world (mostly just Denidoo) can see it. Well, that might seem like a super difficult task, but it isn't because automation makes things super simple for us!