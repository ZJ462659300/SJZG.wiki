替换
 find . -type f -name "*.php" -exec sed -i 's/admup\.cfp\.cn/tj-admup\.cfp\.cn/g' {} \;
 find ./ -type f -name '*.php' -exec sed -i 's/219.239.94.108/219.239.94.122/g' {} \;
 
 find ./ -type f -name '*.*' -exec sed -i 's/\/img01.cfp/\/tj-img01.cfp/g' {} \;
 
 ftp
 ftpstats ；ftpstats -h；ftpstats -A 213.56.80.213；ftpstats -s /data/ftpdir/maxppp
 ftop -i eth0
 
 /usr/bin/axel -n 10 -o 460129764.jpg "`php GetLargestImage.php 460129764`"
 
 cat /var/log/proftpd/xferlog |grep multibits|awk '{print $8/$6/1024}'
 
 
 yum provides php-mcrypt
 
 ftptop
 iftop -F 213.56.80.213/32 
 iftop -P -n -i em4
 nload
 
/usr/bin/axel -n 10 -o a.jpg "http://xx"
 
 杀
 kill `ps axu|grep 'ztid_kwd_update.php' |awk '{print $2}'`
 
 netstat -ltunp
 kill -9 25220 && /usr/local/openresty/nginx/sbin/nginx
 
 mount -t nfs 219.239.94.111:/bank/bank10 /bank/bank10
 
 cat www.cfp.cn_15-access_log |awk -F' ' '{print $1}'|sort|uniq -c|sort -n
 grep 182.118.13.19 www.cfp.cn_15-access_log|awk -F' ' '{print $12}'|sort|uniq -c|sort -n
 
 转换1个dmesg时间
 date -d "1970-01-01 UTC `echo "$(date +%s)-$(cat /proc/uptime|cut -f 1 -d' ')+2320455.387488"|bc ` seconds"
 
 ipvsadm -L -n
 ipvsadm -e -t 219.239.94.127:80 -r 219.239.94.114:80 -w 0
 ipvsadm -e -t 219.239.94.127:80 -r 219.239.94.114:80 -w 3
 
 mysqldump -uroot -p --lock-tables=false "-w 1 limit 1000" sphinxsearch > /tmp/mysql_tmp/sphinxsearch.sql
 mysqldump --lock-tables=false --default-character-set=latin1 -u root -p ph logsell -t -w "selltime >='2014-12-02 15:00:00' and selltime <='2014-12-02 15:50:00'" > test.sql
 
 mysql --default-character-set=latin1 -uroot -p ph <130_picout.sql 
 mysqldump --lock-tables=false --default-character-set=latin1 -u root -p ph picout -t -w "outid in (460432058,460432850,460432880)" >130_picout.sql
 
 kill 360193;
 slave stop;
 SET GLOBAL SQL_SLAVE_SKIP_COUNTER=1; START SLAVE;
 
cat httpd.conf|grep -v '#'|grep -v '^$'
 
find `pwd` -name '*.php' -exec grep -H 'getbasedir' {} \;
 
find /tmp -type f -mtime -13
 
hdparm -t /dev/sda3
 
wget xxx -O output.jpg
 
SELECT DISTINCT CONCAT('User: ''',user,'''@''',host,''';') AS query FROM mysql.user;
 show grants for photo@'203.131.230.173';
 flush PRIVILEGES;
 
 screen -S InfotimeDown
 screen -ls 显示当前存在的screen
 screen -r xx 切换到指定的xx数字，screen里去。ctrl+a+d 退出当前的screen kill 14179
 screen -rd xx 由于突然断网或其他因素，导致screen是Attached，无法进入（先detach再进入） 
 
 yum install mlocate
 
 /etc/init.d/cron start
 
 mount -t nfs -o bg,soft 219.239.94.121:/data/ftpdir /ftp1212
 
 vi /etc/exports
 /bank/pic 219.239.94.0/24(rw,no_root_squash,sync)
 exportfs -r
 
 
 fuser -cu /mount_point 
 
 fuser -ck /mount_point 
 
 fuser -c /mount_point 
 
 umount /mount_point 
 
 iostat -d -x 1
 
 du -s *|sort -nr
 
 for((i=10;i<=23;i++));do ls -lt /data/ftpdir/hanimage.bak|grep jpg|grep "Sep 22 $i"|awk '{sum += $5};END {print sum/1024/1024}' ;done
 for((i=10;i<=23;i++));do ls -lt /data/ftpdir/hanimage.bak|grep jpg|grep "Sep 22 $i"|wc -l ;done** ====
 
 nohup php test.php 2>&1> ./test.txt &
 nohup php check_if_pic_small.php 2>&1 > check_if_pic_small.txt &
 
 scp *.gz root@219.239.94.118:/opt/data_for_php_code/
 
 ifconfig eth0:0 192.168.10.118 broadcast 192.168.10.255 netmask 255.255.255.0 up
 
 netstat -antp|grep :3306|wc -l
 
 /usr/bin/rsync -auvzP --bwlimit=1000 /data/site/www/cfp 219.239.94.118:/data/cfpwebroot2009
 
 mount -t nfs -o bg,soft,vers=3 219.239.94.145:/bank/bank11 /bank/bank11
 
 
/usr/bin/rsync -auvzP --bwlimit=1000  /data/xxx --exclude=html --exclude=BJIFF2013 --exclude=images --exclude=flash --exclude=uploadnew 192.168.10.118:/data/
 
openssl rand -base64 32
 
//look
iptables -L -n|grep 222.161.212.99
 
//屏蔽
iptables -I INPUT -s 222.161.212.99 -j DROP
 
//放出
iptables -D INPUT -s 222.161.212.99 -j DROP
 
/etc/init.d/iptables save
 
 
screen:
screen -S InfotimeScp 创建
screen -ls 显示当前存在的screen
scree -r xx  切换到指定的xx数字，screen里去。
ctrl+a+d 退出当前的screen
kill 14179 关闭
 
 
101：
 
//redis-cli KEYS "wwwtest_*" | xargs redis-cli DEL
//redis-cli KEYS "www_picout_*" | xargs redis-cli DEL
//redis-cli -p 6380 KEYS "*"|xargs redis-cli -p 6380 DEL
//redis-cli del "wwwtest_group_9608668_fetch_ec98144fb2bf672c677d5014993bf64b"
//redis-cli KEYS "wwwtest_*" | xargs redis-cli DEL
//redis-cli info|grep mem
 
 
redis-cli -h 192.168.10.116 -p 6379 hkeys  www_hash_topic_10659
 
//redis-cli -h 192.168.10.116 -p 6379 get  "www_hash_topic_10659 fetchAll_162483106f2560d654847f8f695d6582"
//redis-cli get "www_topic_19367_fetchAll__f80eda1380d361670f40f81ad494914d"
//redis-cli keys  "*"
//redis-cli keys  "www_picout_460450248*"
 
#查看redis内存
redis-cli -h 192.168.5.106 -p 6380 info|grep mem && redis-cli -h 192.168.5.116 -p 6379 info|grep mem
 
#查看某个键值
redis-cli -h 192.168.10.116 -p 6379 hgetall  www_hash_group_10975556
 
redis-cli hkeys  www_picout_462689250
 
redis-cli -h 192.168.10.102 -p 6380 hget www_hash_picout_457946844 fetch_3faf2f2729b58bc00a9ff17c2b8621c3
redis-cli -h 192.168.10.116 -p 6379 hget  wwwtest_hash_group_7794472 fetch_ff85b960e75d8463535c30adad4e78db
redis-cli -h 192.168.10.116 -p 6379 hgetall  wwwtest_hash_group_7794472 
redis-cli -h 192.168.10.116 -p 6379 hvals  www_hash_topic_10659 
redis-cli -h 192.168.10.116 -p 6379 keys  www_hash_topic_10659|xargs redis-cli  -h 192.168.10.116 -p 6379 DEL
 
ttl www_hash_picout_457946844
 
redis-cli del  www_picout_462689250
 
select count(id) from piclanmu_trigger where redis_del_status =0;
select count(id) from picstgphoto_trigger where redis_del_status =0;
select count(id) from picout_trigger where redis_del_status =0;
 
select count(id) from picout_trigger where sort_in_group_status =0;
 
121:
apt-get install libiptcdata-bin
79:
yum install libiptcdata
 
 
 
#telnet 127.0.0.1 11211
set test 1 60 10敲回车
abcde12345敲回车
STORED
get test
VALUE test 1 10
abcde12345
END
delete test
DELETED
get test
END
quit
 
 
LANG=C 7za x your-zip-file.zip
convmv -f GBK -t utf8 --notest -r .
 
ps aux|grep axel|grep -v 'sh -c'|grep -v 'grep' && ps aux|grep axel|grep -v 'sh -c'|grep -v 'grep'|wc -l  
 
cd /opt/data_for_php_code/log/qiniu_api/ && wc -l `date +%Y-%m-%d`*.log && wc -l `date --date "yesterday" +%Y-%m-%d`*.log && wc -l `date --date "2 days ago" +%Y-%m-%d`*.log && date && w
 
mount -t nfs -o bg,soft  27.112.3.74:/bank/bank1 /bank/bank1
mount -t nfs -o bg,soft  27.112.3.66:/bank/bank2 /bank/bank2
mount -t nfs -o bg,soft  27.112.3.74:/bank/bank3 /bank/bank3
mount -t nfs -o bg,soft  27.112.3.73:/bank/bank4 /bank/bank4
mount -t nfs -o bg,soft  27.112.3.72:/bank/bank5 /bank/bank5
mount -t nfs -o bg,soft  27.112.3.68:/bank/bank6 /bank/bank6
mount -t nfs -o bg,soft  27.112.3.68:/bank/bank7 /bank/bank7
mount -t nfs -o bg,soft  27.112.3.78:/bank/bank8 /bank/bank8
mount -t nfs -o bg,soft  27.112.3.69:/data /bank/bank9
mount -t nfs -o bg,soft 27.112.3.88:/bank/bank10 /bank/bank10
mount -t nfs -o bg,soft 219.239.94.145:/bank/bank11 /bank/bank11
 
 
redis:
redis-cli -h 192.168.5.106 -p 6380 info|grep mem && redis-cli -h 192.168.5.108 -p 6379 info|grep mem
 
 
redis-cli -h 192.168.5.108 -p 6379 set test "xx"
redis-cli -h 192.168.5.108 -p 6379 get test && redis-cli -h 192.168.5.106 -p 6380 get test
redis-cli -h 192.168.5.108 -p 6379 del test
redis-cli -h 192.168.5.108 -p 6379 get test && redis-cli -h 192.168.5.106 -p 6380 get test
 
redis-cli -h 192.168.5.108 -p 6379 keys  "*"|sort|wc -l && redis-cli -h 192.168.5.106 -p 6380 keys  "*"|sort|wc -l
 
diff:
diff -uBb a.txt  b.txt |grep - | awk -F - '{print $2}'
 
网络稳定性测试：
mtr -r -n -c 15000 域名或IP
 
 
 
ls |tr 'A-Z' 'a-z'
find . -name '*.xml'| awk -F "/" '{print $2}'|xargs -I'{}' mv ./{} ./itn_edit_{}
 
find . -name "*.log"| xargs rm -rf "*.log"
 
zip -r itn.zip ./*
 
 
 
 
 
split -l 38929066 /data1/a.txt /data1/aa