# JAVA
查看java进程：ps aux|grep java 
### 日志操作
实时查看日志，并显示之前的200行：tail -200f XXX.log
# 空间
* df -h ：查看硬盘剩余容量
* du -sh * ，du -h --max-depth=1 ：查看当前目录下每项大小
* rm -rf 文件夹 ：删除文件夹
* rm edu_* ：删除edu开头的所有文件
* free -m 内存

# 进程
* netstat -tunlp|grep [端口号]  根据端口查进程号
* ps -ef|grep [进程号] 根据进程号查相关进程信息

# 文件
* find [搜索范围路径] -name [文件名/文件夹名]
* rm -rf [文件名/文件夹名] 删除文件 注意：绝对不要用`/*`删除文件
* tail -200f XXX.log 实时查看

# 防火墙
* service iptables status 或service firewalld status 防火墙状态

