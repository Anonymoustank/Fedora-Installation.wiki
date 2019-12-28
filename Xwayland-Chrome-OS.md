In Chrome OS: sudo mount --bind /run /path/to/fedora/run

In Fedora:
sudo dnf install kwin-wayland
export XDG_RUNTIME_DIR=/run/chrome
export DISPLAY=:0
Xwayland
