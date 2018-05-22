# 安装步骤
1. 安装xcode开发者工具
> 在console中执行安装命令： xcode-select --install
2. 安装Homebrew——包管理器，用于安装OS X上没有的UNIX工具
> 在console中执行安装命令：/usr/bin/ruby -e "$(curl -fsSL --insecure https://raw.githubusercontent.com/Homebrew/install/master/install)"
3. 更新brew
> 在console中执行命令：brew update
4. 安装MongoDB
> 在console中执行命令：brew install mongodb
5. 创建数据目录（设置读写权限）
> sudo mkdir -p /data/db
<br>sudo chomd -R 777 /data/db