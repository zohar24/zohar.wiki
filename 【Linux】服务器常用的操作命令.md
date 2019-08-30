# java
查看java进程：ps aux|grep java 
### 日志操作
实时查看日志，并显示之前的200行：tail -200f XXX.log
# 空间
* df -h ：查看剩余容量
* du -sh * ，du -h --max-depth=1 ：查看当前目录下每项大小
* rm -rf 文件夹 ：删除文件夹
* rm edu_* ：删除edu开头的所有文件