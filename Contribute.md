We hope you are interested in contributing to Staff Management project. See how you can do that:

**1**. Fork: 

  Access https://github.com/utfpr-gp-tsi/sm-semec and fork it.

**2**. Getting your fork

Access your git profile and find the **sm-semec** repository.

**3**. Cloning your fork:

Clone the project in a folder of your preference to start developing:
```
$ git clone https://github.com/utfpr-gp-tsi/sm-semec.git
```

**4**. Enter in your fork:
```
$ cd sm-semec
```

**5**. Adding reference to main sm-semec repository:
```
$ git remote add upstream https://github.com/utfpr-gp-tsi/sm-semec.git
```

**6**. Show all repositories in your git instance with this command:
```
$ git remote -v
```

Result will show remotes like this:
```
origin  git@github.com:yourUser/sm-semec.git (fetch)
origin  git@github.com:yourUser/sm-semec.git (push)
upstream  git@github.com:utfpr-gp-tsi/sm-semec .git (fetch)
upstream  git@github.com:utfpr-gp-tsi/sm-semec .git (push)
```

# Developing your contribution:

**1**. Go to the master branch:

```
$ git checkout master
```

**2**. Update the origin and upstream repositories:
```
$ git pull upstream master && git push origin master
```

**3**. Create a branch to develop your contributions:

Define a name that reminds what you are developing.

```
$ git checkout -b name-your-branch
```


# Sending Pull Request

Pull Request (PR) is used after developing to send a request to add contribution in the main repository.

**1**. Add all changes:
```
$ git add .
```

**2**. Commit and set message to define what was done:
```
$ git commit -m "message"
```

**3**. Update your local repository from upstream:
```
$ git checkout master
$ git pull upstream master
```

**4**. Run the commands to check the code quality.
```
$ docker-compose exec app composer analyse
```

**5**. Run the tests and check if all tests are green.
```
docker-compose exec app ./vendor/bin/phpunit --coverage-text
```

**6**. Rebase your branch:
```
$ git checkout your-branch
$ git rebase master
```

**7**. Send your contribution to your repository:
```
$ git push -u origin your-branch
```

