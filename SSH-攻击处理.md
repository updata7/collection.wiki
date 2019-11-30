## 问题
    linux /var/log/btmp 记录所有SSH登陆失败的ip信息，
    用命令 lastb 可查看，清空 echo > /var/log/btmp 后，发现不一会儿又冒出了很多数据，
    证明有人正在攻击本服务器，尝试破解密码

## 解决
    方法一
         以root用户登陆服务器后执行以下命令，实现每日自动更新hosts.deny列表
         `wget https://raw.githubusercontent.com/zhangnq/scripts/master/bash/sshbl_deny.sh -O /etc/cron.daily/sshbl-deny
         chmod +x /etc/cron.daily/sshbl-deny`
    方法二
         1、安装 fail2ban（yum install or apt install 的方式）
         2、增加sshd的配置，如
            `vi /etc/fail2ban/jail.d/sshd.local`
                  `[ssh-iptables]
                   enabled  = true
                   filter   = sshd
                   action   = iptables[name=SSH, port=ssh, protocol=tcp]
                   logpath  = /var/log/secure
                   maxretry = 5
                   bantime  = 604800`
           如果是debian或ubuntu系统，logpath需要修改成/var/log/auth.log
         3、启动
            systemctl start fail2ban.service
            或 service fail2ban start
            或 /etc/init.d/fail2ban start
     方法三
         修改默认端口号22
         vi /etc/ssh/sshd_config
         改完重启sshd服务 systemctl restart sshd.service
         之后设置防火墙，放行新端口号即可