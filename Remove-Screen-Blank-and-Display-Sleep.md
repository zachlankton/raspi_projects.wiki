In Terminal

`sudo nano ~/.config/lxsession/LXDE-pi/autostart`

add:
Code: Select all

```
@xset s 0 0
@xset s noblank
@xset s noexpose
@xset dpms 0 0 0
```

Select All (from above code), then right click 'copy', then in '/autostart', 'paste' so it looks like this:
```
@lxpanel --profile LXDE-pi
@pcmanfm --desktop --profile LXDE-pi
@xscreensaver -no-splash
@xset s 0 0
@xset s noblank
@xset s noexpose
@xset dpms 0 0 0
```

save with 'Ctrl' + 'x' key, then 'y', then 'enter'

then:
Code: Select all

`sudo reboot`

You will reboot and you are done. ;) No screensaver, no screen blanking, no monitor power saving mode.