# Development Environment Setup

## Vagrant on Windows
    start menu->cmd
    #You should be in c:\Users\<windows username>\
    mkdir polyglot #make a directory in windows
    vagrant init hashicorp/precise32
    vagrant up

Use putty or vagrant ssh (use scoop install openSSH via PowerShell for vagrant ssh) to loginto the vagrant machine.

Option 1) 

    sudo apt-get install git
    cd /vagrant
    git clone git@github.com:FrozenSquirrels/polyglot.git
    cd polyglot
    sudo ./vagrant_setup.sh
    #set your_email@exmaple.com to your github email account.
    git config --global user.email "your_email@example.com"

Option 2) 

Install [sourcetree](https://www.atlassian.com/software/sourcetree/overview) from atlassian. Connect it to your github account and checkout the source code into c:\Users\<windows users>\polyglot\

You can now edit file via windows via the the shared directory (http://docs.vagrantup.com/v2/synced-folders/)
or connect via ssh and use something like vi/vim in Linux with your favorite editor.

## ChromeDriver
https://devblog.supportbee.com/2014/10/27/setting-up-cucumber-to-run-with-Chrome-on-Linux/