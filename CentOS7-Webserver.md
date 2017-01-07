## Centos Apache2 (httpd) server

1) yum install -y httpd

2) Edit /etc/httpd/conf/httpd.conf

Change document root

3) firewall-cmd --permanent --add-service=http

4) firewall-cmd --reload

5) systemctl start httpd

6) systemctl enable httpd


