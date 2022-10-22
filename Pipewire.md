# pipewire

> last updated: 24/09/22

```
[tham@void ~]$ sudo xbps-install pipewire alsa-pipewire
...

[tham@void ~]$ sudo vim /usr/share/pipewire/pipewire.conf 
...
# uncommend the following
#"/usr/bin/pipewire" = { args = "-c pipewire-pulse.conf" }
...

[tham@void ~]$ sudo mkdir -p /etc/alsa/conf.d
[tham@void ~]$ sudo ln -s /usr/share/alsa/alsa.conf.d/50-pipewire.conf /etc/alsa/conf.d
[tham@void ~]$ sudo ln -s /usr/share/alsa/alsa.conf.d/99-pipewire-default.conf /etc/alsa/conf.d

[tham@void ~]$ vim ~/.config/sway/config
...
# Autostart
exec pipewire
...

# integration with waybar
# get the latest from the github repo: https://github.com/smasher164/pw-volume
[tham@void ~]$ cd .local/bin/
[tham@void bin]$ wget https://github.com/smasher164/pw-volume/releases/download/v0.4.0/pw-volume-x86_64
...
[tham@void bin]$ chmod +x pw-volume-x86_64
```

# verify pipewire is activated
```
[tham@void ~]$ pactl info
```

# references
```
https://docs.voidlinux.org/config/media/pipewire.html
https://www.reddit.com/r/voidlinux/comments/lp5w87/how_i_got_pipewire_working_on_void_as_a_pulse/
```