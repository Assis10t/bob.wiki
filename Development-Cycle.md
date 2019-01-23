## Development Cycle
<img src="https://i.imgur.com/n4F5kJw.png" width="500px">

[This](http://rogerdudler.github.io/git-guide/) is a short and simple guide on how to use git.

### Create Issue
<img src="https://i.imgur.com/F2le0pM.png">

### Create Branch
```bash
git checkout beta
git pull
git checkout -b i18 # The branch name should be "i" followed by the issue number.
```
### Commit & Push
```bash
git add path/to/file
# Alternatively, git add --all to include all changes.
git commit -m "Brief description of the changes."
git push origin i18
```
### 