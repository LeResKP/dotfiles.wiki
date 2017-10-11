# Computer installation

## Fedora

### /etc/sudoers
    echo "username ALL=(root) NOPASSWD: ALL" >> /etc/sudoers

### Git / vim / tmux
    sudo dnf install git gitk vim vim-enhanced tmux

### fedora settings
    sudo dnf install gnome-tweak-tool

    # Tab only on the current workspace
    gsettings set org.gnome.shell.app-switcher current-workspace-only "true"

    # Switch workspace
    gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-1 "['<Super>1']"
    gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-2 "['<Super>2']"
    gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-3 "['<Super>3']"
    gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-4 "['<Super>4']"

### Dev
    sudo dnf install nginx
    sudo dnf install nodejs npm
    sudo npm install -g @angular/cli
