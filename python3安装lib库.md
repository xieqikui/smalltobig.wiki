# python3安装lxml
mac自带python2，安装python3后，在console上默认显示的python2.通过设置环境变量，可以在console上显示python3.设置如下：

1.在终端上运行命令：
pip3 install cssselect
（打开配置文件）

2.写入python的外部环境变量（本人的版本是3.4）
export PATH=${PATH}:/Library/Frameworks/Python.framework/Versions/3.4/bin

3.重命名python
alias python="/Library/Frameworks/Python.framework/Versions/3.4/bin/python3.4"
（这步很重要，直接关系到默认启动的python版本是否修改）

4.关闭文件后，在终端调用 source ~/.bash_profile

5.在终端调用 python，查看是否修改成功