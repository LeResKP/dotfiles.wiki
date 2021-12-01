# Computer installation

## Fedora

### /etc/sudoers
    echo "username ALL=(root) NOPASSWD: ALL" >> /etc/sudoers

### Git / vim / tmux
    sudo dnf install git gitk vim vim-enhanced tmux

### Dev
    sudo dnf install ack
    sudo dnf install nginx
    sudo dnf install nodejs npm
    sudo npm install -g @angular/cli

### git-sh
    git clone git://github.com/rtomayko/git-sh.git
    cd git-sh
    make
    sudo make install

### gnome tweak tool
    sudo dnf install gnome-tweak-tool

### Fedora config
    # List the schema and get keys
    gsettings list-schemas | grep shell
    gsettings list-keys org.gnome.shell

    # Tab only on the current workspace
    gsettings set org.gnome.shell.app-switcher current-workspace-only "true"

    # Set the number of workspace static and equal to 4
    gsettings set org.gnome.shell.overrides dynamic-workspaces "false"
    gsettings set org.gnome.desktop.wm.preferences num-workspaces "4"

    # Switch workspace
    # Find the existing mapping
    gsettings list-recursively | grep '<Super>1'
    # Disable switch to application
    gsettings set org.gnome.shell.keybindings switch-to-application-1 []
    gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-1 "['<Super>1']"
    gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-2 "['<Super>2']"
    gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-3 "['<Super>3']"
    gsettings set org.gnome.desktop.wm.keybindings switch-to-workspace-4 "['<Super>4']"

    # Show date in top bar
    gsettings set org.gnome.desktop.interface clock-show-date true

### vim config
    git clone https://github.com/LeResKP/vim-config
    cd vim-config
    make
    make install

### tmux config

TO BE DONE


### git config
    git config --global user.name "X X"
    git config --global user.email "xxx@gmail.com"
