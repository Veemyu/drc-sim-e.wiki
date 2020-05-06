# Dependencies
Debian / Ubuntu (apt Package Manager)\
`sudo apt install libssl-dev libnl-genl-3-dev gcc make`

Arch Linux (pacman Package Manager)\
`sudo pacman -S openssl libnl gcc make`

# Get source

`git clone --recursive https://github.com/alinach120602/drc-hostap-e`

# Modify Config

```
cd drc-hostap-e/wpa_supplicant && \
cp ../conf/wpa_supplicant.config ./.config
```

# Make

`make`

# Install
```
sudo cp wpa_supplicant /usr/local/bin/wpa_supplicant_drc && \
sudo cp wpa_cli /usr/local/bin/wpa_cli_drc
```
