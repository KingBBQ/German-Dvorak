# Installation Linux (Fedora)

cp to:
/usr/share/X11/xkb/symbols/de_Dvorak

## Apple keyboards: `@` and `ä` may appear swapped

The layout uses two key positions:

- `<TLDE>` = key at the top left, left of `1`
- `<LSGT>` = the small ISO extra key next to Left Shift (`< >`)

The `hid_apple` kernel driver decides which of these two positions a key reports,
depending on its `iso_layout` parameter. In auto mode (`-1`) it only swaps when the
keyboard reports the country "International ISO" - a Bluetooth Magic Keyboard does
not, so nothing is swapped and `@` and `ä` come out reversed. Older kernels always
swapped for this keyboard model, so the same layout file works on Manjaro.

For the Magic Keyboard the value must be `1`:

```bash
cat /sys/module/hid_apple/parameters/iso_layout                 # show current value
echo 1 | sudo tee /sys/module/hid_apple/parameters/iso_layout   # test, works immediately
sudo cp etc/modprobe.d/hid_apple.conf /etc/modprobe.d/hid_apple.conf   # make it permanent
```

The value from the conf file is used on every boot. Do not swap the two lines in the
symbols file - that would break the layout on machines where the driver does not swap.

