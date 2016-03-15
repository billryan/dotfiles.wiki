# Mac OS X

## Files

The keystrokes necessary for cutting and pasting files on the Mac are as so:

1. **Command+C** copies the files or documents, note they won’t be ‘cut’ yet
2. **Command+Option+V** pastes the documents into the new location, cutting it from the prior locating and moving it to the new location

- [Cut and Paste](http://osxdaily.com/2011/07/29/cut-and-paste-mac-os-x-lion/)

Show a File's path with spotlight(Command)

- [Show a File's Path in Spotlight with a Keyboard Shortcut](http://lifehacker.com/show-a-files-path-in-spotlight-with-a-keyboard-shortcut-1659652118)

### Keyboard Mapping

- [osx - Using Caps Lock as Esc in Mac OS X - Stack Overflow](http://stackoverflow.com/questions/127591/using-caps-lock-as-esc-in-mac-os-x)
- [A useful Caps Lock key - BrettTerpstra.com](http://brettterpstra.com/2012/12/08/a-useful-caps-lock-key/)

### zsh

首先使用brew安装较新的zsh, 使用chsh更改默认zsh-`chsh -s /usr/local/bin/zsh`，改变之前要将`/usr/local/bin/zsh`加入`/etc/shell`。

- [修改系统的默认shell – Imagine::Blog.new](http://blog.yuaz.net/archives/292)

中文乱码问题：

设置LC环境变量即可。

在终端下输入

`vim ~/.zshrc`

在文件内容末端添加：

```
export LC_ALL=en_US.UTF-8  
export LANG=en_US.UTF-8
```

接着重启一下终端，或者输入

`source ~/.zshrc`

一切就OK了。

- [oh-my-zsh中文乱码问题 « 一任阶前点滴到天明](http://hearrain.com/2013/04/738)

### TeX

Yosemite的安装注意事项见 [Yosemite - MacTeX - TeX Users Group](https://tug.org/mactex/yosemite.html) 

1. 下载mactex, 略大，完整版2G以上，到校内PT上下载就好了。
2. 下载完后到`/Applications`下找到`Tex`目录，打开`TeX Live Utility`，顶部菜单栏`Configure`->`Manage Repository`，设置更新源为网速较快的点，中科大的源相对相对比较可靠。
3. 首先更新`Utility`工具，随后更新其他包。(右键选择Updata All)

### Python

使用pyenv管理Python版本，在下载anaconda时文件较大，使用代理和多线程下载较好。

首先创建`cache`文件夹：

```
mkdir -p "$(pyenv root)/cache"
```

使用aria2c多线程下载。

```
http_proxy=http://219.228.127.230:8888 aria2c --file-allocation=none -s 4 http://repo.continuum.io/archive/Anaconda-2.1.0-MacOSX-x86_64.sh
```

避免每次pip之后都运行`pyenv rehash`-https://github.com/yyuu/pyenv-pip-rehash

使用pyenv不方便指定pypi源 - https://github.com/yyuu/pyenv/issues/95

- [关于 Python 的版本和开发环境管理 – 麥町|乌冬](http://udonmai.com/work/about_python_version_and_environment_mangement.html)
- [Q: Using shims instead of copies of the Python binary? · Issue #7 · yyuu/pyenv-virtualenvwrapper](https://github.com/yyuu/pyenv-virtualenvwrapper/issues/7)
- [Managing Python on OS X with pyenv](http://tbb.co/managing-python-on-os-x-with-pyenv/)

### pandoc

```
brew install pandoc pandoc-citeproc
```

### Browser

1. [Safari 8 (Yosemite): Safari 键盘及其他快捷键](http://support.apple.com/kb/PH19282)
2. [键盘快捷键 - Chrome帮助](https://support.google.com/chrome/answer/157179?hl=zh-Hans)

### dircolor

目录及文件 ls 配色。

1. 使用 GNU 替代 OS X 的命令行工具
2. 下载 dircolor-solarized, `git clone ... ~/src/`
3. 首先测试, eval `dircolors ~/src/.../db`
4. 无误后添加至`~/.zshrc`, 需要在最后加入，因为涉及到 PATH


- [seebi/dircolors-solarized](https://github.com/seebi/dircolors-solarized)
- [使用Solarized的ls配色 | Jim Liu's Blog](http://jimliu.net/2013/11/20/use-solarized-dircolors/)

### Git

设置 .gitignore, 可以考虑设置一个全局的，以免每次都添加。

- [Ignoring files - User Documentation](https://help.github.com/articles/ignoring-files/)

### Imagemagick

- merge/convert multiple files to one pdf - [linux - merge / convert multiple pdf files into one pdf - Stack Overflow](http://stackoverflow.com/questions/2507766/merge-convert-multiple-pdf-files-into-one-pdf), 
## Image Processing

- exiftool
- imagemagick

## HTTP

- [jkbrzt/httpie: CLI HTTP client](https://github.com/jkbrzt/httpie)