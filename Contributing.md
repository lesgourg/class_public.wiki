Setting up git locally
----------------------


Whether you are familiar with git or not, this section will explain
you how to set up git and work with the CLASS code locally. If you
already have git and know how to use it, skip to
[configuration][Configuration].

### Basic

First off, you need git ! Git is a version control system, like svn,
but with many important differences. If you are lucky enough to have a
linux, simply use your package manager. Mac users will want to have a
look at [this website](http://git-scm.com/download), and go through
the old versions (`1.8.0.1`) if your version of Mac Os X is below
`10.5`. You can also use macports, think or homebrew.

Git only handles the local part, but to share our work with others, we
need a central server, with authentification and so on. We chose
[Github](http://github.com) to do this. You need then to configure git
on your machine to work well with this site.


### Configuration

Your first need a Github account. This is a free process, so go ahead.

As it is often the case, there is a hidden file in your home called
`~/.gitconfig` that holds all the options you want to use when working
with git. Copy paste the below text in this file, and replace username
entries with appropriate values, and the line with `vimdiff` and `vim`
with your own choice of editors.


    [user]
        name = FirstName SecondName
        email = class-user@university.somewhere
    [color]
        ui = auto
    [merge]
        log = true
        tool = vimdiff
    [core]
        editor = vim
    [alias]
        co = checkout
        st = status
        br = branch
        re = remote
        ci = commit
        tree = log --decorate --graph --date=relative --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(cyan)<%an>%Creset' master
        tree-clean = log --oneline --decorate --graph --first-parent --date=relative --pretty=format:'%Cred%h%Creset -%C(yellow)%d%Creset %s %Cgreen(%cr) %C(cyan)<%an>%Creset' master



### Cloning the repository

You are now ready to clone the public repository locally, by going
into a suitable folder, and do

    $ git clone https://username@github.com/lesgourg/class_public.git class

where username is your Github account name. You should be asked your
Github password too. Then, go to the just created directory:

    $ cd class/
    $ git branch
    * master

As you can see, you are only following the master branch, as intended.



Developing your version of CLASS
--------------------------------


### Starting

There exist on the private repository a `devel` branch, that is used
internally to develop the code. The policy is that modifications are
done only to the `devel` branch, and merged into the master when
reaching a stable enough state. You can see this by doing

    $ git tree

You will see, starting from version 2.0.0 (hash 782f5a8), a branched structure of
commits. All the commits on the left hand side of the branch
correspond to commits to the master branch, that are actually mergers
from the development branch.

The merge is done with the git flag `--no-ff`, which creates a new
commit for the merging, and keeps the information that this work comes
from another branch.

To look only at the stable commits, simply issue:

    $ git tree-clean

You will be presented to only these commits. These ones are the one
you should branch off if you want to develop your own version of
class. Imagine you want to implement `feature`, you can do the
following:

    $ git pull
    $ git branch feature
    $ git checkout feature

The first command makes sure you are up to date with the master
branch. You then create a new branch called `feature`, and go on this
last one by checking-out on it.

You can then develop your code.


### Keeping up to date with the master


~~~ warning
This is to be done only in case of a severe hotfix that really affects
the way the code works. Otherwise, only merging from the feature to
the devel is acceptable.
~~~


Imagine you worked a bit, committed several modifications to your
`feature` branch. However, we pushed also some modifications to the
master, for instance some patch, that might affect you.

To keep up to date, simply checkout the master branch and pull from
the repository

    $ git co master
    $ git pull

This will fast-forward the master branch (since you did not edit it).
You can then checkout your branch, and merge the master.

    $ git co feature
    $ git merge master


### Sending us the modification

If you - or we - think that the work you have done might benefit more
persons than just you, we would like to be able to merge it into the
main code, to make it available to all.

Jesus Torrado: can you write a paragraph here to explain how it is
done, for the pull-request ?

Miguel Zumalacarregui: should I then upload my modified versions on a separate repo (e.g. in miguelzuma/class_whatever)? 