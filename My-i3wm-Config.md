# Welcome to the i3config wiki!

i3 config Location
`~/.config/i3/config`

To change Monitor order/resolution use terminal `xrandr` for GUI use `arandr`

Hide default i3wm bar, open `~/.config/i3/config` , scroll down to see bar {}, 
`bar{
   mode hide
}`


Polybar , install `polybar`

generate config by copying `/etc/polybar/config.ini` to `~/.config/polybar/`
create polybar folder if it doesn't exist

create bash file `launch.sh` this fill will triger command to launch the bar 
[ read polybar wiki here](https://github.com/polybar/polybar/wiki)

Restore Nitrogen setting `exec --no-startup-id nitrogen --restore`

Launch Polybar `exec --no-startup-id /home/candra/.config/polybar/launch.sh `

Remove Window Tittle Bar `for_window [class="^.*"] border pixel 4`

Add Gaps `gaps inner 9`
`gaps outer 9`