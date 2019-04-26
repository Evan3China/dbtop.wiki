# Environment
##### OS        : CentOS 7.6
##### CDH       : 6.0.1
##### StreamSets: 3.8.1

# Software Download
#### [Cloudera Manager 6.0.1](https://archive.cloudera.com/cm6/6.0.1/)
#### [CDH 6.0.1](https://archive.cloudera.com/cdh6/6.0.1/)
#### [StreamSets]()

# Installation Steps
### 1. Create local repository
###### mount /dev/cdrom /media

###### rm -f /etc/yum.repos.d/*.repo
###### cat >> /etc/yum.repos.d/CentOS-Media.repo <<!
###### [c7-media]
###### name=CentOS-$releasever - Media
###### baseurl=file:///media
###### gpgcheck=0
###### enabled=1
###### gpgkey=file:///media/RPM-GPG-KEY-CentOS-7
###### !

#### 2. Install tools
###### yum install -y wget net-tools

#### 3. 配置主机名
###### sed -i 's/^\:/#\:/' /etc/hosts
###### cat >> /etc/hosts <<!
###### 192.168.100.121    namenode01.saicfinance.com  namenode01
###### 192.168.100.122    namenode02.saicfinance.com  namenode02
###### 192.168.100.141    datanode01.saicfinance.com  datanode01
###### 192.168.100.142    datanode02.saicfinance.com  datanode02
###### 192.168.100.143    datanode03.saicfinance.com  datanode03
###### !

#### 4. 关闭防火墙
###### systemctl stop firewalld.service
###### systemctl disable firewalld.service

#### 5. 关闭SELinux
###### sed -i '/^SELINUX=/c SELINUX=disabled' /etc/selinux/config

#### 6. 禁用透明大页面压缩
###### echo never > /sys/kernel/mm/transparent_hugepage/defrag
###### echo never > /sys/kernel/mm/transparent_hugepage/enabled

###### 并将上面的两条命令写入开机自启动/etc/rc.local
###### cat >> /etc/rc.local <<!
###### mount /dev/cdrom /media

###### #Config for CDH
###### echo never > /sys/kernel/mm/transparent_hugepage/defrag
###### echo never > /sys/kernel/mm/transparent_hugepage/enabled
###### !

#### 7. 优化交换分区
###### echo "vm.swappiness = 10" >> /etc/sysctl.conf
###### sysctl -p

# 配置 Cloudera Manager 仓库(所有节点)
###### wget http://192.168.100.1/cloudera-repos/cm6/6.0.1/redhat7/yum/cloudera-manager.repo -P /etc/yum.repos.d/
###### rpm --import http://192.168.100.1/cloudera-repos/cm6/6.0.1/redhat7/yum/RPM-GPG-KEY-cloudera
###### yum repolist

# Install Cloudera Manager
###### 1. 安装 JDK
###### yum install oracle-j2sdk1.8 -y

###### 2. 安装 CM Server
###### yum install cloudera-manager-daemons cloudera-manager-agent cloudera-manager-server -y

###### 安装 Agent (Data Node)
###### yum install cloudera-manager-daemons cloudera-manager-agent -y

###### 3. 安装数据库(namenode01)
###### yum install mariadb-server -y

###### 4. 配置/etc/my.cnf

###### 5. 启动MariaDB
###### systemctl enable mariadb
###### systemctl start mariadb

###### 6. 初始化数据库
###### /usr/bin/mysql_secure_installation

###### 7. 安装 MySQL JDBC 驱动(所有节点)
###### wget http://192.168.100.1/cloudera-repos/mysql-connector-java-5.1.46.tar.gz
###### tar xf mysql-connector-java-5.1.46.tar.gz
###### mkdir -p /usr/share/java/
###### cp mysql-connector-java-5.1.46/mysql-connector-java-5.1.46-bin.jar /usr/share/java/mysql-connector-java.jar
###### rm -fr mysql-connector-java-5.1.46*
###### ll /usr/share/java/mysql-connector-java.jar

###### 8. 为Cloudera Manager各组件创建数据库
###### mysql -u root -pcloudera <<!
###### CREATE DATABASE hive DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON hive.* TO 'hive'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE scm DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON scm.* TO 'scm'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE amon DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON amon.* TO 'amon'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE rman DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON rman.* TO 'rman'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE hue DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON hue.* TO 'hue'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE metastore DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON metastore.* TO 'hive'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE sentry DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON sentry.* TO 'sentry'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE nav DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON nav.* TO 'nav'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE navms DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON navms.* TO 'navms'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE oozie DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON oozie.* TO 'oozie'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE activity_monitor DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON activity_monitor.* TO 'activity_monitor'@'%' IDENTIFIED BY 'cloudera';
###### CREATE DATABASE report DEFAULT CHARACTER SET utf8 DEFAULT COLLATE utf8_general_ci;
###### GRANT ALL ON report.* TO 'report'@'%' IDENTIFIED BY 'cloudera';
###### show databases;
###### !

###### 9. 设置 Cloudera Manager 数据库
###### /opt/cloudera/cm/schema/scm_prepare_database.sh mysql -h 192.168.100.121 --scm-host namenode01 scm scm cloudera

###### 10. 配置CDH的软件包 parcels(namenode01)
###### cd /opt/cloudera/parcel-repo
###### wget http://192.168.100.1/cloudera-repos/cdh6/6.0.1/parcels/manifest.json
###### sha=$(grep -B 1 el7.parcel manifest.json | grep hash | cut -d'"' -f4)
###### parcel=$(grep -B 1 el7.parcel manifest.json | grep parcelName | cut -d'"' -f4)
###### echo $sha - $parcel
###### echo $sha > $parcel.sha
###### wget http://192.168.100.1/cloudera-repos/cdh6/6.0.1/parcels/CDH-6.0.1-1.cdh6.0.1.p0.590678-el7.parcel
###### chown cloudera-scm.cloudera-scm /opt/cloudera/parcel-repo/*

###### 11. 启动 Cloudera Manager Server
###### systemctl start cloudera-scm-server
###### systemctl status cloudera-scm-server

###### less /var/log/cloudera-scm-server/cloudera-scm-server.log

