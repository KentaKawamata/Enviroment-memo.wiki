### 1, git-completion.bashをダウンロードする

[ダウンロードページ](https://github.com/git/git/tree/master/contrib/completion)

```
$ sudo mkdir -p /usr/local/git/contrib/completion/
$ cd /usr/local/git/contrib/completion/
$ sudo cp ~/git-completion.bash ./
$ source git-completion.bash
```

### 2, bashrcに以下を追加

```shell-session:.bashrc
# git settings
source /usr/local/git/contrib/completion/git-completion.bash
GIT_PS1_SHOWDIRTYSTATE=true
export PS1='\[\033[32m\]\u@\h\[\033[00m\]:\[\033[34m\]\w\[\033[31m\]$(__git_ps1)\[\033[00m\]\$ '
```

```
$ source ~/.bashrc
```