# Lazy guide 

clone the repo
```
git clone https://github.com/TheLinuxGuy29/fastfetch-configuration
```

now just cut that fastfetch folder inside fastfetch-configuration and paste it in ~/.config

to use it just run
```
fastfetch --config ~/.config/fastfetch/config_zerotwo.jsonc
```
```
fastfetch --config ~/.config/fastfetch/config_alya.jsonc
```
```
fastfetch --config ~/.config/fastfetch/config_chizuru.jsonc
```

even batter bind keys in your hyprland config
```
bind = SUPER_SHIFT, z, exec, $terminal --hold sh -c "fastfetch --config ~/.config/fastfetch/config_zerotwo.jsonc"
bind = SUPER_SHIFT, c, exec, $terminal --hold sh -c "fastfetch --config ~/.config/fastfetch/config_chizuru.jsonc"
bind = SUPER_SHIFT, m, exec, $terminal --hold sh -c "fastfetch --config ~/.config/fastfetch/config_miku.jsonc"
bind = SUPER_SHIFT, a, exec, $terminal --hold sh -c "fastfetch --config ~/.config/fastfetch/config_alya.jsonc"
```
super + shift + z for Zero Two
super + shift + c for chizuru
super + shift + a for alya 

**Just make sure you use kitty terminal**