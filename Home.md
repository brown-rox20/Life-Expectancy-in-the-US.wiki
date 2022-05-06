Welcome to the 05022022DataFinalProject wiki!

Note: This link also shows a good flow :  https://github.com/Kunena/Kunena-Forum/wiki/Create-a-new-branch-with-git-and-manage-branches


Ideal GitHub workflow

The ideal GitHub flow:
* Make sure you’re updated with the `main` branch:
    * git checkout main
    * git pull
* Create new branch from the main branch:
    * git checkout -b your-branch-name
* Write some code on your branch, commit it, and push it up:
    * Write and save some code
    * git add .
    * git commit -m “succinct message that explains what changed”
    * If first time pushing up branch:
        * git push -u origin your-branch-name
    * Else:
        * git push
* Once you think your code is ready for review, make sure (again) that your code is updated with the main branch:
    * git checkout main
    * git pull
    * If it says “already up to date” you’re good to go
    * Otherwise:
        * git checkout your-branch-name
        * git merge main
        * Fix any merge conflicts if there are any
* Next create a pull request. There’s several different ways to do this as outlined in this GitHub doc: https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request
* Go to your pull request and request a review from each team member:
￼
* Team members should review the pull request and either approve or leave comments to suggest changes

 for comments directly relating to the code (or readme or whatever), we should be leaving comments in the pull request itself in GitHub. This way we don’t have to play a game of telephone by reading from Slack for what to change, and we can all see the suggestions in GitHub. To do this, do the following:

* Go the Pull Requests tab in GitHub
* Choose the pull request you want to review
* Go to the Files Changed tab
* Click or highlight the lines you want to leave a comment on and leave a comment
￼

Even better (for smaller suggestions), you can directly suggest the change as a commit by clicking the “Add a suggestion” button in the comment view:

￼

It can make things easier for the person who wrote the code, because they can commit the change directly in GitHub and don’t have to try and translate what they think you meant to what you actually wanted.


* Once you get an approval, merge in your code:
￼



If someone has an open pull request and has requested a review, that pull request should take priority and should be given an approval or a review with comments should be submitted. Even if you have ideas to add more on to it, we should wait until the code is merged in, and then create a new pull request with your changes. This will help us avoid merge conflicts, which happens when two different people work on the same file at the same time.

