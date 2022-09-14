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

# 获取/修改超级管理员root的密码
         a、 切换目录：cd /opt/gitlab/bin
         b、执行 ：sudo gitlab-rails console production 命令 开         始初始化密码
         c、在irb(main):001:0> 后面通过          u=User.where(id:1).first 来查找与切换账号（User.all          可以查看所有用户）
         d、通过u.password='12345678’设置密码为         12345678(这里的密码看自己喜欢)：
         e、通过u.password_confirmation=‘12345678’ 再次确         认密码
         f、通过 u.save!进行保存（切记切记 后面的 !）
         g、如果看到上面截图中的true ，恭喜你已经成功了，         执行 exit 退出当前设置流程即可。
         h、回到gitlab ,可以通过 root/12345678 这一超级管理员账号登录了
         i、至此大功搞成。
         j、剩下来的就是享受成功带来的gitlab乐趣了。

# 配置文件默认路径
        /var/opt/gitlab/git-data/repositories/：仓库默认存储目录
        /opt/gitlab： 应用程序代码和相应的依赖程序
        /var/opt/gitlab：gitlab数据存放路径 gitlab-ctl reconfigure 命令编译后的应用数据和配置文件
        ，不需要人为修改配置/etc/gitlab： 配置文件目录
        /etc/gitlab/gitlab.rb gitlab配置文件
        /var/log/gitlab：此目录下存放了 gitlab 各个组件产生的日志
        /var/opt/gitlab/backups/：备份文件生成的目录

```



