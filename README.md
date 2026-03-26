## GIT session
### step 1: open terminal and crate a directory using below commands
```bash
mkdir delete_me
```

```bash
cd delete_me
```
### step 2: setup git credentials here of tudip only
```bash
git config --local user.name "Fistname Lastname"
```
```bash
git config --local user.email "firstname.lastname@tudip.com"
```
### step 3: clone the repo using below command
```bash
git clone https://git.tudip.com/gt-batch-041/gt-batch-04.git
```
> Enter username : `firstname.lastname` <br>
> Enter passoword: `token of gitlab`

### step 4: After cloning go into the folder

```bash
cd gt-batch-04
```

### step 5: Create and switch to your branch from master using below command:

```bash
git switch -c yourname-branch
```

### step 6: Create your file and add some content into it, any file such as bash or python or javascript

> add `echo` or `print` statements in it you can use `nano` to do that

### step 7: After creating file add it to the staging area using command below:

```bash
git add your_filename
```
> use `git status` command to see your file(s) has been added to the staging area (if its green means it got added)

### step 8: Great now commit your changes:

```bash
git commit -m "add simple python file"
```
> use your commit message accordingly i am adding python file so i am using that message

### step 9: Now push your commit to the remote:

```
git push origin your_branch_name
```
> use the same username and password that we used earlier in step 3.

### step 10: All done Congrats! check remote repo that your branch is their with your files.

