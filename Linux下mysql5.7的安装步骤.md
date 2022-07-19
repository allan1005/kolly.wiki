# 1 检查工作
## 1.1 删除已有的相关包

在安装前需要确定现在这个系统有没有 MySQL，如果有那么必须卸载。尤其是新的 CentOS 7 系统，它自带mariaDB数据库，所以需要卸载掉。
查找已安装的MySQL软件包：
`rpm -qa|grep mysql`

