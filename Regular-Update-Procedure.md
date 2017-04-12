As the central contact point for the public, the site's primary purpose is to host a list of upcoming public cryptoparty events. This includes the monthly privacy workshops, as well as one-off public events like install parties at a conference, or a university. This information will need to be periodically updated as past events happen, and new events are scheduled. This is the rough process for updating the events list. This will require some familiarity with git source control and text editing.

1) Download the repo (if you haven't already), update your master branch to pull in any changes, and create a new branch for your changes:
```
    $ # clone the repo, if you don't already have it
    $ git clone git@github.com:Cryptoparty-Ann-Arbor/Cryptoparty-Ann-Arbor.github.io.git
    $ # make sure you're on master! Then pull in any updates others have made.
    $ git checkout master
    $ git pull origin master
    $ # create the new branch for your update
    $ git checkout -b 'update/may-2017'
```

2) Edit index.md in your favorite text editor (vim). Remove past events, add new events, and make sure information is accurate. I recommend sticking with the existing format. Also note how links are specified in the markdown that Jekyll uses.
3) Review your changes, commit them, and send your branch up to github's repo for others to review.
```
    $ # is anything already staged to commit? untracked files you have to add?
    $ git status
    $ # Look at all tracked changes
    $ git diff
    $ # add all changes in index.md. For extra credit, experiment with 'git add -p' later on.
    $ git add index.md
    $ # review all changes staged for commit
    $ git diff --staged
    $ # Everything looks good! commit and push our work up
    $ git commit -m "Added upcoming events!"
    $ git push origin update/may-2017
```

4) Log in to github, navigate to the github pages repo, and open a pull request to merge this branch into master. You may also have to let people know that there's a pull request that needs review.
5) Once others have had a chance to review/test your changes, and they check out, merge! Once the changes are in master, they will go live on http://a2crypto.party within minutes.