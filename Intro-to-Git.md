It's not that bad...I swear.

## Intro
Hey there new DE'er!

Have you worked with Git before? If so, great! No need to read this. Otherwise, you've got lots to learn. Git is a wonderful version-control tool used by most companies in the tech industry (unless you're Facebook or Wordpress and decide to be super cool and use svn or Perforce...meh). It is a really powerful tool when used correctly and learning it will be invaluable to your career as a software engineer should you happen to travel down that path.

I'll do my best in this "tutorial to get you setup with Git on the DE repo...if you feel lost or like something might be missing, let me know––it's highly possible as this hasn't been through very many iterations of newcomers.

While Git isn't GitHub's proprietary technology (see [Deveo](https://deveo.com/) and [Bitbucket](https://bitbucket.org/), it's arguable that GitHub is the most popular. Applying for an internship? They'll likely want to see things you've worked on through GitHub. For that reason, we use GitHub.

Also, there will likely be lots of acronyms in this tutorial because...well...computer science. While it would be helpful for me to explain every single one, it's also really helpful to learn your way around Google and do a bit of research on some of these terms––god knows, you'll be spending lots of time on Google<sub>and StackOverflow</sub> in the near future.

## Installing Git On Your Machine
Git is a CLI tool. While there _are_ [GUI](https://media2.giphy.com/media/C7ouYygtupQfm/giphy.gif) tools available you should probably get comfortable using the CLI...plus you feel more like a `1337 H4X0R` that way. Below are installation instructions for Git. Most of the team uses a Unix environment...if you can, please join us. If not, most versions of Windows [now have Bash shells available](https://msdn.microsoft.com/en-us/commandline/wsl/about) too :)

### Windows
There are also a few ways to install Git on Windows. The most official build is available for download on the Git website. Just go [here](http://git-scm.com/download/win) and the download will start automatically. Note that this is a project called Git for Windows, which is separate from Git itself; for more information on it, go to [the project website](https://git-for-windows.github.io/).

### MacOS
Go to `http://git-scm.com/download/mac`. Download the installer and have at it! Easy peasy.

Sometimes MacOS gets a bit cranky and tells you to do stuff with XCode...if that's the case, just do what it tells you. XCode is a pretty big install so it could take a bit of time...it's worth it.

### Linux
This one is a bit tougher. Installing Git depends on your distro to some extent. For example, if you're on Debian (yay Kali & Ubuntu!) you can use `apt-get` which is a wonderful tool for downloading things on Linux. If you're on a Fedora distro, which I'm admittedly less familiar with, you can run `sudo dnf install git-all` and you should be gucci.

If neither of those work for you, go [here](http://git-scm.com/download/linux). It should be able to help...hopefully.

### I don't run one of these OSs because I'm a hipster
Get out of here. We don't need you with your FreeBSD or whatever. Shoo! Honestly though, there's probably a tutorial online for installing on a different setup. Just use the Google machine.

### Note: if you absolutely **hate** using CLIs, I recommend [SourceTree](https://www.sourcetreeapp.com/) as a pretty decent GUI.

## I Have Git...Now What?
Great! I'm so proud of you. Now comes the fun stuff. You get to work with our projects now. DE has worked on several tech projects throughout the years––the Bandersnatch, DE Care Boxes, a Catering Calendar, an UberEats-esque project called DEats––we have lots here. Go ahead and head to the [DE repo](https://github.com/DenisonEnterprises) and select a project that looks interesting to you. If you've been assigned a project already, click on that project to save yourself some time in the future.

### The Main Git Commands
Like I mentioned before, Git is an incredibly powerful source management tool. You can `bisect` or `stash` or `rebase` or `merge` branches...however, as it turns out, many amateur Git-peeps don't really do this. For many, they'll only use four main commands:
```
MacBookPro:~ DEdev$ git add .
MacBookPro:~ DEdev$ git commit -m "I changed stuff"
MacBookPro:~ DEdev$ git push origin master
```
and then...
```
MacBookPro:~ DEdev$ git pull origin master
```

In fact, we did this for our team when it was just one person working on a project. However, our projects have become larger and we have more people to look things over––so we shall!

### Git Commands' and Terms' Meanings
* Repository - A project on GitHub. A place where all of the code for one thing is stored. Often referred to as "repo".
* `master` - The main branch. A branch is a version (Ah! Version control!) of your codebase. Master typically holds the most up-to-date version of a project. For our purposes, this should not be edited directly...
* Issue - as you could probably guess, an issue is something wrong in a project. They can be filed on GitHub under specific repos by clicking on the "Issues" tab and then clicking "New issue"
* `git clone` - A way to copy an existing Git repo to your local machine. For example, to get the Bandersnatch repo on your computer, you might run `git clone https://github.com/DenisonEnterprises/snatch.git`.
* `git commit` - Probably the single most important Git command. Committing allows you to submit changes to a repo with a little message (a commit message) saying what you did. When committed, these changes only take effect locally.
* `git add` - A command all Git-users will use. `add` allows you to, as the name would suggest, add files to your content queue for the next commit. Because of this, you can be selective with which files you'd like to add to a commit.
* `git push [branch] [repo]` - Pushing allows you to share your committed changes with a remote (or non-local) repo. The branch and repo sections aren't always necessary...you can set a default upstream to always send them to.
* `git merge` - Occasionally you'll run into the issue that someone else is editing the same file and around the same lines as you...uh oh, how does the machine know which changes should remain?!? You merge and then deal with the merge conflicts.
* `git pull [branch] [repo]` - Pulling allows you to bring remote changes to your local machine. If someone else makes changes and pushes them and they get merged, you'll have to pull to get the most recent version of the codebase.
* `git rebase [branch]` - This is an easy way to update the current branch you're working on if you are a bit behind. Similar to and easier than merging in a lot of cases.
* `HEAD` - `HEAD` is basically just a pointer to the current "working space" in the repo.

Now you know some Git commands 'n stuff! I know...it's a lot, but it gets easier with time and a bit of use.

### DenEn Git Guidelines
* Master should always be deployable. Test your code thoroughly before opening a PR (I'll get to this) to merge to master.
* Create branches off of master for feature and bugfix work.
* Always rebase (and merge if needed) before issuing a pull request.
* Ensure that files containing sensitive information (password, emails, dnumbers, etc) are omitted via the `.gitignore` file. This _has_ cause problems in the past.

## Common Git Tasks
### Create A Fork
You'll need to do this before you can start to contribute to a repo!

1. Find the repo you want to fork (<a href="https://github.com/DenisonEnterprises">our org</a> should be a good place to start).
2. Click the Fork icon in the upper right-hand corner to create your own forked repo. This copies the repo from `https://github.com/DenisonEnterprises/<repo>` to `https://github.com/<your_username>/<repo>`
3. On your forked repo page (again, `https://github.com/<your_username>/<repo>`...this should be visible from your profile) click "Clone and Download" and then copy the `https` link to your clipboard
4. In a local shell, choose a directory, clone the repo there, set your upstream, and have a party.

### Add an upstream to the org repo
After you clone and fork a repo, you'll need an upstream to keep your copy in sync.
```
MacBookPro:~ DEdev$ git remote add upstream git@github.com:DenisonEnterprises/<repo-name>.git
```

### Update your fork
```
# commit your changes on your branch first!
git checkout master
git pull upstream master
git push origin master
```

### Create a new branch
Make sure you do this from master (unless you have a specific reason not to).
```
MacBookPro:~ DEdev$ git checkout -b <new-branch-name-here-yo>
```

### Issuing a Pull Request (PR)
Once you've completed fixing an issue or adding a feature (which technically should probably be filed as an issue `¯\_(ツ)_/¯`) you should open a PR to have it reviewed by someone on the team and (hopefully) get it merged into master. Once it's approved, it'll be moved to prod! Yay! Woo! You've contributed to a DE project! But first...
1. Update your fork (commits and that stuff)
2. Checkout your branch that's done and `git rebase master` to ensure you won't run into any problems with merging.
3. `git push -u <your-github-username> <the-repo>`
4. Visit the DE project repo (not your fork!) on GitHub and notice the little button at the top that says "Open Pull Request". Click that and fill out the following information: 
   1. Fill in any reviewers (the dev lead should always be included on our projects).
   2. Add the issue the PR is related to (a link would be nice)
   3. Describe the what, why, and how of your changes.
5. Open the PR and wait for approval!

## Links
### Practice Git
* https://try.github.io/
* https://github.com/git-game/git-game
* https://www.codecademy.com/learn/learn-git

### GUIs
* SourceTree - https://www.sourcetreeapp.com/
* GitHub - https://desktop.github.com/