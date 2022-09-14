# 1 安装依赖

在安装前需要确定确定系统的版本，比如我的是centos8,就需要gitlab 8x系列版，并且安装前需要安装依赖：<br/>
```
yum -y install policycoreutils openssh-server openssh-clients postfix
systemctl enable postfix && systemctl start postfix
```
+ 添加GitLab仓库,并安装到服务器上<br/>
```
curl -sS https://packages.gitlab.com/install/repositories/gitlab/gitlab-ce/script.rpm.sh | sudo bash
sudo yum install gitlab-ce
```
安装成功效果如图：<br/>
![image](https://user-images.githubusercontent.com/94037891/190129987-9cbe8fd6-aa4a-4351-a0eb-fe9eaf7e3f4c.png)



# 2  安装完毕后，需要修改配置文件，让其远程连接生效
改端口和超时：<br/>
`vim  /etc/gitlab/gitlab.rb`
![image](https://user-images.githubusercontent.com/94037891/190130805-812de45d-e479-4883-b48f-1f829a6b2124.png)

```
gitlab-ctl reconfigure  # 重置  执行时间略长
#  到这里就安装好了
 gitlab-ctl start # 启动所有 gitlab 组件
 gitlab-ctl stop # 停止所有 gitlab 组件
 gitlab-ctl restart # 重启所有 gitlab 组件
 vim /etc/gitlab/gitlab.rb# 修改默认的配置文件
 gitlab-ctl status # 查看服务状态
 gitlab-ctl reconfigure # 启动服务
```
