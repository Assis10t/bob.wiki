## Development Cycle
<img src="https://i.imgur.com/n4F5kJw.png" width="500px">

If you're not familiar with git, check out [this](http://rogerdudler.github.io/git-guide/) short and simple guide. This guide talks about specific commands, but if you're new to git, it may be easier to use a visual tool like [Github Desktop](https://desktop.github.com/), [GitKraken](https://www.gitkraken.com/) or what's built into a text editor like [VS Code](https://code.visualstudio.com/). If you have any questions, reach out to Oktay on Slack.

Before we start, let's talk about what each branch is for:
* **Issue branches:** These branches each represent an issue, and all work on the said issues will be done here. Once work is done and tested, these will be merged to the `beta` branch.
* **`beta` branch:** Contains versions of the source that have been tested individually, but haven't been tested together yet. Once all parts in the `beta` branch are tested together, they will be merged to `master`.
* **`master` branch:**  Contains versions of the source that have all been tested and known to work together. This branch is what will be used in the demos to make sure everything goes according to plan.

### Create Issue
<img src="https://i.imgur.com/F2le0pM.png">

An issue represents some work that needs to be done. It can be assigned to yourself or others, depending on who will be doing the work. You don't have to go over the top with the description. Just make sure you set the tags, related project and milestone (deadline) it needs to be done by. It may seem like a hassle to create an issue for every bit of work that needs doing, but in the long run it will make managing everything a lot easier.

### Create Branch
When you want to start doing the work, you need to create a branch for it first. 
```bash
git checkout beta                  # Switch to the branch you'll be starting off of.
git pull                           # Make sure you have the latest version of that branch.
git checkout -b i18-add-balloons   # The branch name should be "i" followed by the issue number and a few words to describe the issue.
                                   # Make sure you use dashes (-) instead of spaces in branch names.
```
### Commit & Push
As you're doing the work, make sure you're making frequent commits. Ideally, each commit will represent a small change you made, and someone looking at your commit messages will have a general idea of what you were doing. 
```bash
git add path/to/modified/file(s)  # Alternatively, git add --all to include all changes.
git commit -m "Added more balloons to the robot"
git push origin i18
```
### Pull Request
<img src="https://i.imgur.com/UUfGu0g.png" width="500px">

Once you're done with making your changes, and you've made sure you included proper testing and documentation where necessary, you can create a pull request to the `beta` branch. You don't have to include any description here, except the phrase `Closes #18`. This lets Github know that once this pull request is accepted, it should close the mentioned issue. See [here](https://help.github.com/articles/closing-issues-using-keywords/) for more details.

For your pull request to be accepted, you need to have it reviewed by someone else first. This is to ensure that the code quality is consistent, and adequate testing and documentation is done.

_Note: This requirement isn't strictly enforced, so you could simply accept your own pull request and merge with the `beta` branch yourself. In most cases, doing so is a bad idea. You should only do this when making changes to non-code (documentation etc.), or you really know what you're doing._

### Code Review
```diff
function getBalloonCount() {
-    return 5;
+    return 5; //FJB Are you sure this is enough balloons?
}
```

Code Reviews are a great way to ensure code quality, adequate testing & documentation, and also helps people become better programmers. Doing a code review is pretty simple. You simply look at the changes in the pull request, and see if they're up to standard. You can then either approve the pull request, or comment on what you think needs to be changed. 

Commenting can be done in two ways. You can simply leave a comment under the pull request, or you can make a commit to that branch with comments in the source code. When making comments in code, make sure you include your initials so that they're easier to find.

If a pull request doesn't go through code review, the author then needs to make the necessary changes, remove any review comments in code, and ask for another review. This cycle continues until the standards are met.

### Merge & Close Issue

If everything went well, your pull request will be accepted, your changes will be merged with the `beta` branch, and your issue will be closed. Now you can start working on something else for now.

After a while, your work on the `beta` branch will be tested with all other parts of the project, including the robot. If everything goes well, the `beta` branch will be merged to `master`, and saved as a known working version that we can rely on for future demos.