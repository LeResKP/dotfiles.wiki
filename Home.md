# Computer installation

## Fedora

### /etc/sudoers
    echo "username ALL=(root) NOPASSWD: ALL" >> /etc/sudoers

### Git / vim / tmux
    sudo dnf install git gitk vim vim-enhanced tmux

### fedora settings
    sudo dnf install gnome-tweak-tool

### Dev
    sudo dnf install nginx
    sudo dnf install nodejs npm
    sudo npm install -g @angular/cli