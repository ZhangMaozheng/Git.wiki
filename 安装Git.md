```
$ git
The program 'git' is currently not installed. You can install it by typing:
sudo apt-get install git
```
Linux会友好地告诉你Git没有安装，还会告诉你如何安装。

#### Debian或Ubuntu Linux
```
sudo apt-get install git
```
#### linux其它版本
通过源码安装，先从Git官网下载源码，依次输入：./config，make，sudo make install这几个命令安装
#### Mac OS X上安装Git
从AppStore安装Xcode，Xcode集成了Git，运行Xcode，选择菜单"Xcode" -> "Preferences"，在弹出窗口中找到"Downloads"，选择"Command Line Tools"，点"Install"就可以完成安装了。
#### Windows安装Git
从https://git-for-windows.github.io下载msysgit(Windows版的Git)，然后按默认选项安装即可。
安装完成后，在开始菜单里找"Git" -> "Git Bash"，蹦出一个类似命令行窗口的东西，就说明Git安装成功！

```
$ git config --global user.name "Your Name"
$ git config --global user.email "email@example.com"
```