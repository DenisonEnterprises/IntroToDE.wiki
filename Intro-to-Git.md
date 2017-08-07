# Working with Git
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

### Linux
This one is a bit tougher. Installing Git depends on your distro to some extent. For example, if you're on Debian (yay Kali & Ubuntu!) you can use `apt-get` which is a wonderful tool for downloading things on Linux. If you're on a Fedora distro, which I'm admittedly less familiar with, you can run `sudo dnf install git-all` and you should be gucci.

If neither of those work for you, go [here](http://git-scm.com/download/linux). It should be able to help...hopefully.

### I don't run one of these OSs because I'm a hipster
Get out of here. We don't need you with your FreeBSD or whatever. Shoo!

### Note: if you absolutely **hate** using CLIs, I recommend [SourceTree](https://www.sourcetreeapp.com/) as a pretty decent GUI interface.