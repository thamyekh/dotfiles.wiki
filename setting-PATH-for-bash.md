> last updated: 25/09/22

```
[tham@void ~]$ vim .bashrc
... [append to the end]
# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/.local/bin" ] ; then
    PATH="$HOME/.local/bin:$PATH"

[tham@void ~]$ source .bashrc
# alternatively open a new bash terminal

# configure .profile as well
[tham@void ~]$ vim .profile
... [append to the end]
# set PATH so it includes user's private bin if it exists
if [ -d "$HOME/.local/bin" ] ; then
    PATH="$HOME/.local/bin:$PATH"
fi

# reboot the system
[tham@void ~]$ sudo reboot

# todo:
see pam_environment as an alternative, but it is believe to be deprecated
```

# verify PATH
```
[tham@void ~]$ echo $PATH
```

# references
```
https://askubuntu.com/questions/1408441/whats-the-purpose-of-home-bin-directory
https://stackoverflow.com/questions/14637979/how-to-permanently-set-path-on-linux-unix
```