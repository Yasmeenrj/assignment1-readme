# Section A — Basic Linux commands

### Q1
```bash
pwd
```

### Q2
```bash
ls -la
```

### Q3
```bash
mkdir -p robot_ws/src/navigation robot_ws/src/localization robot_ws/config robot_ws/logs
```

### Q4
```bash
touch main.cpp config.yaml README.md
```

### Q5
```bash
cp -r robot_ws backup
```

### Q6
```bash
mv config.yaml robot_config.yaml
```

### Q7
```bash
tail -n 20 system.log
```

### Q8
```bash
which python3
```

### Q9
* `cd /` : Navigate to the system root directory (Root directory)
* `cd ~` : It takes you directly to the current user's home directory
* `cd ..` :Go back one step to the parent directory
* `cd -` : Return to the previous directory you were in before the last navigation step 

### Q10
```bash
man chmod
chmod --help
```

# Section B — Intermediate Linux commands

### Q11

```bash
find ~ -type f -name "*.cpp"

find ~ -type f -iname "*.cpp"
```

### Q12

```bash
grep -ri "ERROR" --include="*.log" .
```

### Q13

```bash
grep -c "WARNING" robot.log

grep -ic "WARNING" robot.log

```

### Q14

* `echo "Robot started" > robot.log` : Overwrites the existing file or creates a file if the file of the mentioned name is not present in the directory
* `echo "Robot started" >> robot.log` : Appends the existing file or creates a file if the file of the mentioned name is not present in the directory

### Q15

```bash
python3 navigation.py > output.log 2> errors.log
```

### Q18

```bash
df -h
du -sh robot_ws
```

### Q19

* Compress
```bash
tar -czvf robot_backup.tar.gz robot_ws
```
* Extract
```bash
tar -xzvf robot_backup.tar.gz
```
**Q20.** Explain the purpose of each symbol and give an example.

| Symbol | Purpose |
| :---- | :---- |
| `\|` | On its own, it serves to redirect the output from one command to another
and when a backslash \ is placed before it its special function is ignored and it is treated as an ordinary text character |
EX:
grep "error\|warning" system.log

| `&&` | To link two commands together such that the second command is executed only if the first command succeeds|
EX:
sudo apt update && sudo apt upgrade

| `\|\|` | The second command is executed only if the first command fails |
EX:
cd /nonexistent_folder || echo "Not found"
| `&` | Running a command in the background |
EX:
python3 navigation.py

| `*` | Matches any sequence of characters in file and folder name |
EX:
ls *.py
| `$` | It is used before a variable name to obtain the value stored within it |
EX:
echo $PATH


## **Section C — Advanced Linux commands**

**Q21. Finding large files**
```bash
find /home -type f -size +500M 2>/dev/null
```

**Q22. Advanced filtering**
```bash
awk -F',' '$2 == "active" && $3 > 70 {print $1}' robots.txt
```

**Q25. Symbolic and hard links**

```bash

ln original.txt hardlink.txt  : It will continue to work

ln -s original.txt symlink.txt  :the link becomes a "broken link" because it can no longer find the file it points to

```
#the relationship between links and inodes
Inode: A data structure in Linux that stores file metadata
Hard Link: Shares the same inode with the original file Both filenames refer to the same file data
Symbolic Link: Has its own inode and stores the path to the target file

**Q26. Network Troubleshooting**

### IP address

```bash
hostname -I
```

### network interfaces 

```bash
ip addr show
```
### remote host connectivity

```bash
ping "The ip of the device we want to test"
```
### Display the routing table

```bash
ip route show
```

### listening TCP/UDP ports

```bash
sudo ss -tulnp
```

**Q27. Find and delete**
```bash
### find 
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -print

### delete
find ~/robot_ws/logs -type f -name "*.log" -mtime +7 -delete
```

**Q28. System resources**
### CPU consumption per process

```bash
top
```
### RAM consumption per process

```bash
ps aux
```
### Available memory

```bash
free -h
```
### GPU utilization (NVIDIA)

```bash
nvidia-smi
```
### Disk usage

```bash
df -h
```
### Top five processes consuming the most memory

```bash
ps aux --sort=-%mem | head -n 6
```

**Q29. Bash scripting**
```bash
#!/bin/bash

if [ -d "robot_ws" ]; then
    tar -czf "robot_ws_backup_$(date +%F).tar.gz" robot_ws
else
    echo "robot_ws does not exist."
    exit 1
fi
```

**Q30. Command analysis**

### ps aux
Displays all running processes and their information including CPU and memory usage

### sort -nrk 3
Sorts the output numerically in descending order based on column 3

### head -n 5
Displays the first five lines of the sorted output

### Final Output:
Displays the first five lines of the processes sorted by CPU usage in descending order

### Sorting by Memory Usage Instead of CPU:

```bash
ps aux | sort -nrk 4 | head -n 5
```

## **Section D — Linux permissions and ownership**


**Q31. Understanding permissions**

You execute `ls -l` and obtain:

\-rwxr-x---

Owner

# **rwx**

Value \= 7

Group

# **r-x**

Value \= 5

Others

# **\---**

Value \= 0

Owner: ahmed · Group: robotics · File: launch.sh

Answer the following:

a. What does each permission mean?
Owner (`rwx`)  read write and execute
Group (`r-x`):  read and execute but cannot write
Others (`---`): Have no permissions

b. Can a member of the `robotics` group modify the file? No

c. Can another user outside the group execute it? No 

d. What is the numerical representation of these permissions? 750

Owner: `rwx` = 4 + 2 + 1 = 7
Group: `r-x` = 4 + 0 + 1 = 5
Others: `---` = 0 + 0 + 0 = 0



**Q32. Permission conversion**

Complete the following table.

| Numeric permission | Symbolic permission |
| :---- | :---- |
| `755` | rwxr-xr-x |
| `644` | rw-r--r-- |
| `700` | rwx------ |
| `640` | rw-r----- |
| 770 | `rwxrwx---` |
| 640 | `rw-r-----` |
| 555 | `r-xr-xr-x` |
| 600 | `rw-------` |

**Q33. Setting specific permissions**
a. Using numerical permissions.
```bash
chmod 754 controller.py
```
b. Using symbolic permissions.
```bash
chmod u=rwx,g=rx,o=r controller.py
```

**Q34. Modifying existing permissions**

A file currently has permission `644`.

Without using numerical permissions:

a. Add execute permission to the owner.

```bash
chmod u+x file.txt
```

b. Remove read permission from others.
```bash
chmod o-r file.txt
```
c. Add write permission to the group.

```bash
chmod g+w file.txt
```
d. What is the final numerical permission after all three operations?
760 

**Q35. Ownership and groups**

a. Change the owner to `developer`.

```bash
sudo chown developer robot_ws
```
b. Change the group to `robotics`.

```bash
sudo chgrp robotics robot_ws
```
c. Apply ownership changes recursively.

```bash
sudo chown -R developer:robotics robot_ws
```
d. Add `developer` to the `robotics` group without removing existing group memberships.

```bash
sudo usermod -aG robotics developer
```
e. Verify that the user belongs to the group.

```bash
groups developer
```

**Q36. Directory permissions**

```
The execute (x) permission on a directory grants the user the right to traverse or enter that directory
```

**Q37. Recursive permission challenge**

| All directories | `755` |

```bash
find robot_ws -type d -exec chmod 755 {} +
```
| Regular non-script files | `644` |

```bash
find robot_ws -type f ! -name "*.sh" -exec chmod 644 {} +
```
| Shell scripts | `755` |

```bash
find robot_ws -type f -name "*.sh" -exec chmod 755 {} +
```

**Q38. Understanding umask**

### a. What is the permission of `test.txt`?
 640

### b. What is the permission of `test_dir`?
750

### c. Why are the permissions different?
Because directories begin with 777 while regular files begin with 666

### d. How would you configure the default permissions so that only the owner has access? 
umask 077

**Q39. Special permissions**
### | SUID | `4000` | 
A file with SUID always executes as the user who owns the file, regardless of the user passing the command |
### | SGID | `2000` | 
If set on a file, it allows the file to be executed as the group that owns the file (similar to SUID)
If set on a directory, any files created in the directory will have their group ownership set to that of the directory owner |
### | Sticky bit | `1000` | 
This permission does not affect individual files. However, at the directory level, it restricts file deletion. Only the owner (and root) of a file can remove the file within that directory |


```
-rwsr-xr-x
A regular file (-) with the SUID bit set any user who runs it executes it with the privileges of the file's owner

drwxrwsr-x
The SGID bit is enabled on directory (d) any new file or directory created within it automatically inherits the same group as that directory.

drwxrwxrwt
Directory (d) is writable by everyone and has the sticky bit enabled
any user can create files within it but no one can delete files belonging to others

```

### Why does `/tmp` normally have the sticky bit enabled?
A shared, public directory where any system user can write data and create temporary files Without the "sticky bit" any user would be able to delete or tamper with temporary files belonging to other users or system services within /tmp


**Q40. Shared engineering workspace**

```bash
sudo groupadd -f robotics
sudo usermod -aG robotics ahmed
sudo usermod -aG robotics omar
sudo usermod -aG robotics sara

sudo mkdir -p /opt/robot_project
sudo chown root:robotics /opt/robot_project

sudo chmod 2770 /opt/robot_project
sudo setfacl -d -m g:robotics:rwX /opt/robot_project
sudo setfacl -d -m o::--- /opt/robot_project
```
## **Section E — Git and real-world troubleshooting**

**Q41. Git fundamentals**

Explain the differences between the following four areas.

**Working directory**

The folder on your personal computer where you are currently working and editing your project files
```bash
git status
```
**Staging area**
The central area where you select the files ready for saving
```bash
git add
```

**Local repository**
A copy of the file is saved directly on the pc
```bash
git commit
```

**Remote repository**
A copy of the repository hosted on an external server or platform
```bash
git push
```
```bash
git add .
git commit -m "Describe changes"
git push origin main
```

**Q42. Git repository setup**
```bash

cd ~/robot_ws
git init
git config user.name "Your Name"
git config user.email "your.email@gmail.com"

git add .
git commit -m "message"
git branch -M main
git remote add origin https://github.com/username/robot_ws.git

git push -u origin main

```

**Q43. git checkout main**
```bash
git checkout -b feature/localization

git add .
git commit -m "Add localization module"

git push -u origin feature/localization

git checkout main
git merge feature/localization

git push origin main

git branch -d feature/localization

```

**Q44. Git merge conflicts**

### a. What happened?
A merge conflict occurred because two divergent branches modified the same line in the `controller.cpp` file with different values Git could not automatically determine the correct value and therefore required manual intervention

### b. What does `HEAD` represent here?
The latest commit on the current branch into which we are merging

### c. How do you resolve the conflict if the correct value is `1.5`?
Open the file and replace only the specified line.

### d. What commands complete the merge?
```bash
git add controller.cpp
git commit
```
### e. How can you abort the merge before completing it?
```bash
git merge --abort
```
**Q45. Git reset and revert**


#### `git reset --soft HEAD~1`
* Commit History:Moves `HEAD` and the current branch pointer back one commit to `HEAD~1` 
* Staging Area : All changes introduced in commit `D` remain staged and ready to be committed again
*  Working Directory No working files are modified or deleted.

#### `git reset --mixed HEAD~1` 
* Commit History: Moves `HEAD` and the current branch pointer back one commit to `HEAD~1` 
* Staging Area: **Reset / Cleared** Changes from commit `D` are unstaged

* Working Directory: All modified files from commit `D` remain in your working directory as unstaged changes.

####  `git reset --hard HEAD~1`
* Commit History: Moves `HEAD` and the current branch pointer back one commit to `HEAD~1` (removes commit `D` from the branch history).
* Staging Area: **Reset / Cleared** to match `HEAD~1`.
* Working Directory: **Overwritten / Reverted** to match `HEAD~1` All changes from commit `D` are discarded.

---

#### 4. `git revert HEAD`
* Commit History: **Preserved** Instead of deleting commit `D` Git creates a **new commit** (`E`) on top of `D` that applies the exact inverse of `D`'s changes
* Staging Area:**Clean** after the revert commit is created
* Working Directory: **Updated** so that the files reflect the state before commit `D` was applied, while keeping `D` intact in the history


###  Which Approach is Preferable for a Shared Branch?

* `git revert HEAD`
  1. `git revert` preserves existing commit history by adding a new commit rather than rewriting or deleting past commits
  2.  Using `git reset` on an already-pushed commit requires force-pushing (`git push --force`) which rewrites shared history and causes severe synchronization conflicts for teammates who have already pulled or based work on commit `D`.

  
**Q46. Git stash**


* Write a Git workflow that temporarily saves your current work, switches branches, fixes and commits the bug, returns to your original branch and restores your unfinished work.
```bash

git stash push -u -m "WIP on feature/slam"

git switch main
git pull origin main

git add .
git commit -m "Fix urgent bug on main"
git push origin main

git switch feature/slam

git stash pop 
```
* Explain the difference between:

### git stash apply :
 Applies the changes saved in the stash to the current working directory, while keeping the saved version within the stash list
### git stash pop :
Applies the saved changes to the current working directory then automatically deletes that entry from the stash list once the application is successful

**Q47. Git merge vs rebase**

Scenario A:

```
git switch main
git merge feature
```
A --- B --- C --------- M  (main)
       \             /
        D --- E -----    (feature)

Scenario B:

```
git switch feature
git rebase main
```
A --- B --- C              (main)
             \
              D' --- E'    (feature)

Explain which approach rewrites commit history and why rebasing a shared branch can cause problems.

`git rebase` rewrites commit history (by creating new commits with different hashes and changing the base point)

 because other team members have local copies based on the original commits (D, E) When the history is rewritten and pushed to a shared branch the history in the remote repository diverges from the colleagues ,, leading to duplicate commits, complex merge conflicts, and difficulties with synchronization


**Q48. GitHub authentication and permissions**


a. What are the possible causes of this error?
 Insufficient Repository Permissions
 Cached OR Wrong Credentials
 Expired or Under-Scoped Token
 Branch Protection , Org Policies
b. authentication :Verifying who you are 
 authorization: checking whether your account has read, write, or admin access to the repository

### c. How can you verify the configured remote URL?
git remote -v

### d. Can you use your GitHub account password to authenticate Git operations over HTTPS?
No. GitHub no longer accepts standard account passwords for Git operations over HTTPS
### e. How would you configure authentication using a personal access token or SSH?
Generate a PAT in GitHub  with write permissions to the repository.

Push to the remote and enter your GitHub username and the PAT when prompted for a password
### f. Does successful authentication automatically give you write access to the repository?

g. Would executing `sudo git push` solve this problem? Explain.
No,The 403 error is returned by GitHub's server due to repository authorization rules not local Linux filesystem permissions


**Q49. Recovering lost commits**




