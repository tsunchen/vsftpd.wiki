Welcome to the vsftpd wiki!

[2017-06-25]:
vsftp的继续探究
1. ftp.nlst 以列表的方式列出当前目录下的所有文件；
2. ftp.cwd(r'pub') 修改路径；
3. ftp.pwd() 列出所在当前目录；
4. ftp.dir() 列出文件夹下的文件的详细信息；
5. ftp = ftplib.FTP() 创建FTP实例；
6. ftp.connect('IP', 21) 连接FTP服务器；
7. ftp.login('uname', 'pwd') 用户登录；
8. 上传
     fs = open(r'客户端目录\文件名'， 'rb')
     ftp.storbinary('STOR 服务端文件名'， fs)
9. 下载
     fr = open(r'客户端目录\文件名',  'wb')
     ftp.retrbinary('RETR 服务端文件名',  fr.write)
10. fs.close()或fr.close() 完成uploading或downloading后关闭FTP连接


[2017-06-23]:
1. 安装vsftp于服务器端：yum install vsftpd;
2. 修改/etc/vsftpd/vsftpd.conf文件中以下参数：
    local_umask=777
    anon_mkdir_write_enable=YES（必要时）
3. systemctl status vsftpd.service
    查看服务是否启动ps -aux | grep vsftpd
4. 无法put上载时，检查ftp文件夹属性，chmod 777 【文件夹】；
