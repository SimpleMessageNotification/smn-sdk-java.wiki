# Java SDK 使用说明

欢迎使用SMN服务Java SDK。SMN服务Java SDK 能简化你使用SMN服务的复杂程度。这里向您介绍如何获取SMN服务Java SDK 并开始调用。

# 环境准备

* 1、Java SDK 适用于JDK 6及以上版本。
* 2、要使SMN Java SDK，您需要一个账号。

# SDK 获取和安装

## 在集成开发环境（IDE）中导入 JAR 包

不论您使用了Eclipse还是IntelliJ作为集成开发环境，您都可以通过导入JAR 包的方式来获取SMN 的Java SDK。SMN 服务的JAR 包可以在本项目里获取

## Eclipse 中使用SMN SDK包

* 将下载的 smn-java-sdk-XXX.jar 文件复制到您的项目文件夹中。

* 在Eclipse中，依次选择菜单：工程，Properties，Java Build Path, Add JARs。选中您下载的JAR文件。

# 开始使用

以下这个代码示例向您展示了调用SMN服务SDK 的 3 个主要步骤：

* 创建 实例并初始化

* 创建 API 请求并设置参数

* 发起请求并处理异常

## 配置properties参数

在自已工程里的配置文件里，配置用户名，密码，domainname,endpoint等参数

```
# user name from iam
iam.user.name=******
# domain name from iam
iam.domain.name=******
# user passwd from iam
iam.user.password=******
# regionId 
region.id=cn-north-1
# smn.endpoint
smn.endpoint=smn.cn-north-1.myhwclouds.com
# iam endpoint
iam.endpoint=iam.cn-north-1.myhwclouds.com

```

## 发送短信
```
SmnConfiguration smnConfiguration = new SmnConfiguration();
smnConfiguration.setFilepath("your.properties");//默认 configure/configuration.properties

// 短信发送服务
SmsService smsService = new SmsServiceImpl();
 // 加载配置，未设置加载路径默认加载相对路径config/configuaration.properties
SmnConfiguration smnConfiguration = new SmnConfiguration();
smnConfiguration.setFilepath("config/smn.properties");
smnConfiguration.reload();
System.out.println(smnConfiguration.toString());
smsService.setSmnConfiguration(smnConfiguration);

// 构造请求对象
SmsPublishRequest smsPublishRequest = new SmsPublishRequest();
String endpoint = "1330296****";
String message = "send sms";

smsPublishRequest.setEndpoint(endpoint);
smsPublishRequest.setMessage(message);
// 企业用户可以使用自定义签名，如果不设置短信签名，默认签名【华为云】
smsPublishRequest.setSignId("6be340e91e5241e4b5d85837e67****");

// 发送短信
 Map<String, Object> res = smsService.smsPublish(smsPublishRequest);

```

# API参考
想知道具体的API及参数，请参考SMN消息服务的接口说明


