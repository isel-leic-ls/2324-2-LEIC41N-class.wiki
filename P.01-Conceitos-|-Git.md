<img src="https://www.isel.pt/sites/default/files/NoPath%20-%20Copy%402x_0.png" width="75" height="50">

***
## Conceitos a reter
### GIT
* Necessidade de repositórios código e gestão de versões
* CVS, Source Safe, Subversion, GIT
* Variações GIT: Github, Gitlab, BitBucket, ...
* Generalidades da arquitetura GIT

### Comandos comuns GIT
> **Creates a new Git repository**

```shell
git init
```

> **Displays the state of the working directory and the staging area**

```shell
git status
```

> **adds a change in the working directory to the staging area**

```shell
git add filename
```
```shell
git add *
```

> **Save your changes to the local repository**

```shell
git commit -m <message>
```

> **stages and commits all the modified files in one command**

```shell
git commit -am <message>
```

> **Point to an existing repo and make a clone or copy of that repo at in a new directory**

```shell
git clone <repo url>
git clone https://github.com/isel-leic-ls/FSTN.git
```

> **Upload local repository content to a remote repository**

```shell
git push
```

> **Fetch and download content from a remote repository and immediately update the local repository to match that content**

```shell
git pull
```

> **Switch for a specific tag/Branch**
```shell
git checkout <branch_name>
```


> **Incorporates changes from the named commits into the current branch**
```shell
git merge <branch_name>
```


