Please view this with Chrome or FireFox, Safari does not work with the `webp` images.

作者: [Steven Lian](https://github.com/kingliantop)

在之前的文章中，我介绍了如何使用Azure Container Registry， IOT Edge， IOT Hub来构建智能边界：
![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGjubZg8icbXFNMmPSPB0LibbrgPdLjtkHib5ZSGj4iaQibJBjoSr4lBDC61g/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

然而在中国的Azure上面，ACR还没有落地，IOT Edge处于预览阶段，那么我们如何来构建IOT Edge环境昵？在中国部署和海外Azure上部署又有什么不同昵？本文介绍如何使用开源的容器注册表Harbor和Azure IOT Edge构建边缘智能环境。

我们使用开源软件Harbor作为分发和保存我们docker image的私有容器注册服务器。Harbor是由VMware开发，基于Apache 2 license授权的开源软件。Harbor提供了良好的性能，企业级的安全和身份管理，漏洞扫描和检测，基于角色的权限管理，图形化界面支持等高级特性，非常适合企业级用户使用。

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGEFibPsH5o56SDLNUVsbVDpdvR8nPbEq3vsicA6kRzLZCo4v2PGwiaeviag/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

Azure上Harbor的安装配置
1. 在Azure上创建一台Ubuntu 1604的虚拟机，实际上对Harbor来说，任何支持Docker的Linux虚拟机物理机都可以：

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGdpQ0bjEP5HOY75CfpOrY8QBTkCsV1iaAGBe5nnASkaKfOmLQibickzdibw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

配置DNS name

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGApsjgyvota2fkM6gXzDZpO4D4qwibGzia2cGaxNib4r2oTHsicEcQnfqdw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

2. 创建完成后，使用ssh登录到虚拟机，安装最新的docker以及docker-compose：

$sudo apt-get update

$sudo apt-get install apt-transport-https \

ca-certificates curl \

software-properties-common

 

$ curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add –

 

$ sudo add-apt-repository \

"deb [arch=amd64] https://download.docker.com/linux/ubuntu \

$(lsb_release -cs) \

stable"

 

$ sudo apt-get update

 

$ sudo apt-get install docker-ce

 

为了让当前用户也可以不使用sudo使用docker，运行以下命令：

sudo usermod -aG docker $USER

 

安装最新的docker-compose：

sudo curl -L

https://github.com/docker/compose/releases/download/1.21.2/docker-compose-$(uname -s)-$(uname -m) -o /usr/local/bin/docker-compose

 

sudo chmod +x /usr/local/bin/docker-compose

登录出系统，然后重新登录，运行以下命令测试当前版本和docker：

$docker version

$docker-compose version

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGXNXwTeHDVWjfgKO9NHUtnCrnOtaIiaII8POj0ibeawphANLpXr5dlwlA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

 

3. 下载安装harbor，最新的版本是1.5，由于体积比较大，加上网络问题，国内的用户建议从国内的镜像站点下载：

原始发布版本地址：https://github.com/vmware/harbor/releases

国内下载安装：

wget http://harbor.orientsoft.cn/harbor-v1.5.0/harbor-offline-installer-v1.5.0.tgz

 

4. 解压缩下载的文件，进入harbor目录，其中最为重要的文件就是harbor.cfg文件

$ tar -xzvf harbor-offline-installer-v1.5.0.tgz
![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGecFT9CXabSibp799e3ib2TuJnloRWzozlIB2SKgTP8D0vrm2P0HcLib9w/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)


5. 企业级别的用户使用容器注册表，安全是最基本的要求，所以我们需要打开https，并进行自定的证书签发等工作，这个部分比较复杂，稍不小心就容易做错，下面是具体步骤，作为参考：

A．创建一个cert目录：mkdir cert

B. 创建CA证书,请注意Common Name部分必须完整的写上你之前配置的DNS名称，不要乱写：

openssl req \

-newkey rsa:4096 -nodes -sha256 -keyout ca.key \

-x509 -days 365 -out ca.crt

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGFr3FYT3IWRUXeQW7VQGc71KaRWdHybuAxXA1CYl6vID1rh1HKyn33w/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

C.生成签名请求证书：

 

openssl req -newkey rsa:4096 -nodes -sha256 -keyout stevenrepo.chinanorth.cloudapp.chinacloudapi.cn.key -out stevenrepo.chinanorth.cloudapp.chinacloudapi.cn.csr

 

D. 生成你的容器注册表的签名：

openssl x509 -req -days 365 -in stevenrepo.chinanorth.cloudapp.chinacloudapi.cn.csr -CA ca.crt -CAkey ca.key -CAcreateserial -out stevenrepo.chinanorth.cloudapp.chinacloudapi.cn.crt

 

E．拷贝证书并更新系统证书

sudo cp ca.crt stevenrepo.chinanorth.cloudapp.chinacloudapi.cn.crt /usr/local/share/ca-certificates/

sudo update-ca-certificates

 

F．拷贝证书到Docker的证书目录，并重新启动Docker

sudo mkdir -p /etc/docker/certs.d/stevenrepo.chinanorth.cloudapp.chinacloudapi.cn

sudo cp ca.crt /etc/docker/certs.d/stevenrepo.chinanorth.cloudapp.chinacloudapi.cn/

sudo systemctl restart docker

 

6. 进入到harbor目录，修改关键的harbor.cfg文件，最为关键的部分需要修改：

修改hostname以及SSL证书地址：
![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGy0IoK3IIyHbC3j3nzahWqwtzDrjc8GvT9C5Un0gibELp0hAj3ZIj6nA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)


对于容器注册表的存储部分，你可以使用默认的文件系统，也可以将将所有的images放在Azure Storage上面，因为Azure Storage数据默认保存3份，是持久化的，即使万一harbor主机挂掉了，你的docker image也不会丢，配置存储在harbor.cfg的末尾部分：

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGYWsoUe2STvUFFgasTTCt48vZrD0wLLQJKtcCBAC1u2dA6H9cHe8GaA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

registry_storage_provider_name设置为azure

registry_storage_provider_config设置你的账号名称，密码，容器，需要注意的是：

A. key和value之间一定要注意，需要有一个空格，负责会报错

B. 必须添加realm属性，负责会自动连Azure global，会报错，所以例子配置如下（注意空格）：

registry_storage_provider_config = accountname: repodocker, accountkey: YOURPASSWORD, container: images, realm: core.chinacloudapi.cn

如果需要完整的azure配置信息，可以参考：

https://github.com/docker/docker.github.io/blob/master/registry/storage-drivers/azure.md

 

8. 保存harbor.cfg文件修改，执行安装操作：

$ sudo ./install.sh

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGlAMoRFh6noy9wribkNmkLAiaFNic7bF9AjybIiaUuwApwMOmYhAyehhN0A/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

 ![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGraEDomGzYl0gxfoDj4lw2ic1o5JTbgQK8TCFJP8ibZiaMxnBgVASDpD3Q/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGfIYutXPm0VPxG0CMUhGaw0ViaEjVL1fqDOApI3XVogKaBdcLHwsysgQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

安装完成后，检查harbor服务是否都正常启动，如果有任何问题，请参考/var/log/harbor日志文件进行debug：
![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGfIYutXPm0VPxG0CMUhGaw0ViaEjVL1fqDOApI3XVogKaBdcLHwsysgQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)


9. Harbor对一些端口要求你要开放出来，具体端口见下表，在Azure上可以通过修改NSG的配置来开放这些端口：

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGsdKVr1kM0ibSwqle5ssPu3hnPHOnUzKQutiamjGIVrqR2bupkiaicMXIDQ/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

进入到portal.azure.cn找到你的虚拟机的网络，网络安全组，添加入站规则：
![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGe24SX7s77GTlc1ZDCJBXrficWtcgEhmwBjk0WGM4JLiaOx50D4eOkRHw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)


例如添加80端口如下，一次类推，添加80，443， 4443（可选）端口：
![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGUVVxEAKzQiaqbuTzlsQc3zzrnqaAbTrhBOpKl1aSfScen3FL2PFsReg/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)


10. 登录到harbor并做基础配置，登录到你的harbor UI，地址是你的dns name,然后可以新建项目或者用户：

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OG39icH8LXxhXyeaztxCL2OR85ozZgq9pdxUkFEIx6VdSacMj7GFAEG0w/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGneTrHQ6FhBBRvEyVNtibuL4tVNokNOlrUqhYCTptbVUBfmtlqStnsdA/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)

![](https://mmbiz.qpic.cn/mmbiz_png/aFTGJSzj2Fd4Pkb1KnGRGT66wxK045OGgia72kx4sNMd2vrxzgQkt8jAhCOLkVkYuYTY59ibCrVuOcWQseRrchRw/640?wx_fmt=png&tp=webp&wxfrom=5&wx_lazy=1)



[将人工智能带到物联网边界(1)](http://mp.weixin.qq.com/s?__biz=MzA3Mzk0NDczMw==&mid=2455680481&idx=1&sn=1aea3fc77cad40f3c9e35c9ace4ea1bc&chksm=88ad4e13bfdac7050f47720396d305be6c0b4f58bb39d43a25c2dc28c744ffceaa0b325f3997&scene=21#wechat_redirect)

[将人工智能带到物联网边界(2)](http://mp.weixin.qq.com/s?__biz=MzA3Mzk0NDczMw==&mid=2455680484&idx=1&sn=4139d5c76152d04610a3e005eb5282d3&chksm=88ad4e16bfdac7002fc2a99e459039f224a1ce0c42f4c618a3142ac0af50748d552266830432&scene=21#wechat_redirect)