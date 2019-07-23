# Resolving Merge Conflicts in Pull Requests
When your Pull Request stays hanging for long enough, you or your collaborators might "skip the queues" and be ahead with another PR, leaving your PR in a merge conflict situation. This happens if they happen to edit a file that is also edited in your PR. The following steps will help you overcome this issue.

### 1. Pull the main branch (in this case: master) to your feature branch
```bash
git checkout your-feature-branch
git pull origin master
```

### 2. Edit the files to resolve the conflicts
Use your favorite editor to do so. I recommend Visual Studio Code where you can compare current changes vs incoming changes, accept one or both of them.

### 3. Commit the changes
```bash
git add .
git comit -m "PR merge conflict resolved"
```

### 4. Push the changes to your feature branch
```bash
git push origin your-feature-branch
```

### 5. Check your pull request and confirm that the conflict is gone
Now your PR can be merged