# Java SDK 使用说明

欢迎使用SMN服务Java SDK。SMN服务Java SDK 能简化你使用SMN服务的复杂程度。这里向您介绍如何使用Java SDK 并开始调用。

# 环境准备

* 1、Java SDK 适用于JDK 6及以上版本。
* 2、您需要一个华为云账号。

# SDK 获取和安装

##  获取 JAR 包
* SMN 服务的JAR 包可以在本项目里获取:[SDK的jar包下载地址](https://github.com/SimpleMessageNotification/smn-sdk-java/tree/master/smn-sdk-java-example/SmnExample/lib)  <br/>
* SMN 服务的JAR 包也可以自行打包获取.

## 引入JAR包

* 在Eclipse中，依次选择菜单：工程-> Properties -> Java Build Path -> Add JARs。导入SDK的JAR文件。
* 在IntelliJ中，依次选择菜单： File -> Project Structure -> Modules -> Dependencies -> "+" -> "Jars or directories"
# 开始使用

以下这个代码示例向您展示了调用SMN服务SDK 的 3 个主要步骤：

* 创建服务实例

* 设置配置对象和请求对象

* 发送请求并处理

## 发送短信样例
```
        CloudAccount cloudAccount = new CloudAccount(
                "******",
                "******",
                "******",
                "cn-north-1");

        // if you want custom HTTP parameters
        // or use http proxy, you can use like this
        //ClientConfiguration clientConfiguration = new ClientConfiguration();
        // if you want not use http proxy ,the proxyHost, proxyPort, proxyUserName
        // and proxyPassword not need to set
        //clientConfiguration.setProxyHost("proxycn2.huawei.com");
        //clientConfiguration.setProxyPort(8080);
        // password or username is optional
        //clientConfiguration.setProxyUserName("******");
        //clientConfiguration.setProxyPassword("******");
        // timeout params
        //clientConfiguration.setConnectTimeOut(300000);
        //clientConfiguration.setSocketTimeOut(300000);
        //CloudAccount cloudAccount = new CloudAccount(
        //        "******",
        //        "******",
        //       "******",
        //       "cn-north-1",
        //       clientConfiguration);
        // 
        smnClient smnClient = cloudAccount.getSmnClient();

        // 构造请求对象
        SmsPublishRequest smsPublishRequest = new SmsPublishRequest();
        // 发送手机号码 号码格式 (+)(国家码)(手机号码)
        String phone = "+8618565889669";
        // 短信内容
        String message = "test message";
        // 短信签名,需要在消息通知服务的自助页面申请签名，申请办理时间约2天
        String signId = "6be340e91e5241e4b5d85837e6709104";

        // 设置手机号码
        smsPublishRequest.setEndpoint(phone);
        // 设置短信内容，短信内容中不要出现【】或者[]
        smsPublishRequest.setMessage(message);
        // 设置短信签名
        smsPublishRequest.setSignId(signId);

        // 发送短信
        HttpResponse res = smnClient.smsPublish(smsPublishRequest);
        System.out.println(res);

```

# API参考
API或输入参数相关问题，请查阅[API文档](http://support.hwclouds.com/api-smn/zh-cn_topic_0036017317.html)


