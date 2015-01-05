Git Setup
---------

Git is available on Linux and Windows. 

In Ubuntu Linux you can get it via apt-get:

    sudo apt-get install git

On Windows there are several solutions, we recommend msysgit: http://msysgit.github.io/

### Setup SSH Keys

You can use git with https, but this requires to insert the username and password every time you need to *push* on the server (and to *fetch* or *pull* if the repository is private).
Using ssh will save you some precious time.
In order to use ssh you have to follow the instructions on [Github](https://github.com/settings/ssh)

### Your Identity

The first thing you should do is to set your user name and e-mail address.

```bash
git config --global user.name "John Doe"
git config --global user.email "john.doe@example.com"
```

### Some Color

If you use git mostly from the command line, colors are very useful, you can enable them by running:

```bash
git config --global color.pager true
git config --global color.ui auto
```

### Bash Prompt

Bash prompt can be tweaked to show you in which branch you are by using `__git_ps1`. For example you can replace your default prompt in your `~/.bashrc` file with:

```bash
if [ "$color_prompt" = yes ]; then
    PS1='${debian_chroot:+($debian_chroot)}\[\033[01;32m\]\u@\h\[\033[00m\]:\[\033[01;34m\]\w\[\033[00m\]\[\033[00;32m\]$(__git_ps1 " (%s)")\[\033[00m\]\$ '
else
    PS1='${debian_chroot:+($debian_chroot)}\u@\h:\w$(__git_ps1 " (%s)")\$ '
fi
```

### Git workflow

The owner of each repository is responsible for its maintenance and for setting policies for contributions. He can decided the workflow that better suits his style of development.

Given the average background of the developers in Walkman we should keep things simple and favor contributions from everybody. For these reasons we strongly encourage we limit ourselves to the following workflows:

### Centralized Development

This workflow is the simplest and similar to the one adopted in SVN. People familiar with SVN will have no problems adapting to it.

The instructions here are adapted from [this page](https://www.atlassian.com/git/workflows#!workflow-centralized).

Like Subversion, the Centralized Workflow uses a central repository to serve as the single point-of-entry for all changes to the project. Instead of trunk, the default development branch is called master and all changes are committed into this branch. 

Developers start by cloning the central repository. In their own local copies of the project, they edit files and commit changes as they would with SVN; however, these new commits are stored locally—they’re completely isolated from the central repository. This lets developers defer synchronizing upstream until they’re at a convenient break point.

To publish changes to the official project, developers “push” their local master branch to the central repository. This is the equivalent of svn commit, except that it adds all of the local commits that aren’t already in the central master branch.

        git clone ssh://john@host/path/to/repo.git

In his local repository, user can develop features using the standard Git commit process:

        git status # View the state of the repo
        git add # Stage a file (i.e. include it in the next commit)
        git commit # Commit a file

Remember that since these commands create local commits, John can repeat this process as many times as he wants without worrying about what’s going on in the central repository. 

Once John finishes his feature, he should publish his local commits to the central repository so other team members can access it. He can do this with the git push command, like so:

        git push origin master

This works without problems if nobody has committed other changes to the repository in the meanwhile. If this happens John gets the following error:

        error: failed to push some refs to '/path/to/repo.git'
        hint: Updates were rejected because the tip of your current branch is behind
        hint: its remote counterpart. Merge the remote changes (e.g. 'git pull')
        hint: before pushing again.
        hint: See the 'Note about fast-forwards' in 'git push --help' for details.

In this case John has to import these changes in his local repository before he can push:

        git pull --rebase origin master
        git push origin master

Of course this works flawlessly if there are no conflicts. In case of conflicts GIT prints the following error message:

        CONFLICT (content): Merge conflict in <some-file>

John can resolve the merge conflicts. Run a ''git status'' to see where the problem is. Conflicted files will appear in the Unmerged paths section:

        Unmerged paths:
        (use "git reset HEAD <some-file>..." to unstage)
        (use "git add/rm <some-file>..." as appropriate to mark resolution)
        both modified: <some-file>>

John can edit the file(s) to his liking. Once he is happy with the result, he can stage the file(s) in the usual fashion and let git rebase do the rest:

        git add <some-file> 
        git rebase --continue </some-file>

See [this page](https://www.atlassian.com/git/workflows#!workflow-centralized) for a complete explanation.

### Github workflow

This workflow is similar to the above. However you work in a separate branch repository and then you issue a request to merge the current state of your repository to the original one. This is described here: [Github workflow](http://gitlab.robotology.eu/help/workflow).


### Commit Policies and Best Practices

Commits should be preferably "atomic" - not splittable. That means that every bugfix, feature, refactoring or reformatting should go into an own commit. This, too, improves the readability of the history. Additionally, it makes porting changes between branches (cherry-picking) and finding faulty commits (by bisecting) simpler.

The commit message is very important. It should be something like

    A short description of the commit (50-72 characters)
    <an empty line>
    A long description of the commit, wrapped at 72 characters

### More

A few more setup tricks can be found [here](http://git-scm.com/book/en/Getting-Started-First-Time-Git-Setup)

[Here](git-help) you can find another list of git resources, help, and tutorials.

