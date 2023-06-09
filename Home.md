dnsmasq 配置dns服务器


ssh-rsa AAAAB3NzaC1yc2EAAAADAQABAAABgQCZF75i6xsQje0/eEcotiMewV4EhgTCQNS7m7yqFMzM3XNsYdCoHou7rNaN4WfuO4dZ2sngkJQaE54iN+XhRzfk279c6VzZHVCszYuDnh9kYTIjbKK6B0WY35oa5RqAZ/RIkwJTC6MrHPVJ3XEPtApsGjJWTVU0aJZxk93V7qhCIDy2vtj45FTWd4yRFLCizPPf1uEDsWu3ptC1wJnLT0LmhgDjZ/SaqwQAf1HJe0fXhIp5GCe1uRWTJVoW1i8uPK9g4xLofqJcZtqWSvxbaij84NiHNiVbu535pSNRo4KO/dqJW5F/9V1oz+z94ykkGYTI9ixFUWecosMQSbVoJxleh166BFUm4u5yc0w+TeCn5aijvUfkusTpFSqrwaDt0cbxzAx16vHMiTrCQImmBx2ODnKBnZ5zvqtrl4DsZvn8UqjNtduAmmLN4zUOPej+ukcPfv8Re1AcUoyF3JG3uwSXYv3vtZDqysEO5+KknIv/rWd4ZWxC9A2tzXd9GHMzZ4E= [panda@wenchenglongdeMacBook-Pro.local](mailto:panda@wenchenglongdeMacBook-Pro.local)



如果您的手机和电脑连接到同一个OpenVPN服务器，并且它们获得了相同的IP地址，这可能是因为OpenVPN服务器配置了"client-to-client"选项。
在OpenVPN配置文件中，"client-to-client"选项控制是否允许连接到OpenVPN服务器的客户端之间直接通信。如果启用了"client-to-client"选项，那么所有连接到服务器的客户端将在同一个IP子网内，并获得相同的内部IP地址。
这种配置对于简化网络设置和允许客户端之间的直接通信非常有用，但也可能导致一些限制和安全风险。如果您希望每个连接到OpenVPN服务器的客户端都获得不同的IP地址，您可以在OpenVPN服务器的配置文件中禁用"client-to-client"选项。
在OpenVPN服务器的配置文件中，找到"client-to-client"选项，并将其设置为"no"，然后重新启动OpenVPN服务。这样，连接到服务器的每个客户端将获得不同的内部IP地址。
需要注意的是，如果禁用了"client-to-client"选项，连接到OpenVPN服务器的客户端之间的直接通信将受到限制。如果您需要客户端之间的直接通信，您可以选择启用"client-to-client"选项并接受它们共享相同的IP子网。



#用于查询内网ip
arp -a 


#配置dnsmasq服务  ~/dnsmasq.conf: 可以配置
#	-e "HTTP_USER=foo" \
	-e "HTTP_PASS=bar" \  不要密码可以删掉
docker run \
	--name dnsmasq \
	-d \
	-p 53:53/udp \
	-p 5380:8080 \
	-v ~/dnsmasq.conf:/etc/dnsmasq.conf \
	--log-opt "max-size=100m" \
	-e "HTTP_USER=foo" \
	-e "HTTP_PASS=bar" \
	--restart always \
	jpillora/dnsmasq




sudo lsof -i :80
sudo kill $(sudo lsof -t -i :80)


sudo lsof -i :8080
sudo kill $(sudo lsof -t -i :8080)

￼
创建 docker-compose.yml
version: '3.8'
services:
  app:
    image: 'jc21/nginx-proxy-manager:latest'
    restart: unless-stopped
    ports:
      - '80:80'
      - '81:81'
      - '443:443'
    volumes:
      - ./data:/data
      - ./letsencrypt:/etc/letsencrypt

#运行
sudo docker-compose up -d

1.添加规则
2. 在 dnsmasq上配置dns 和ip解析

刷新dns缓存
sudo dscacheutil -flushcache