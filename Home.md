# Java SDK 使用说明

欢迎使用SMN服务Java SDK。SMN服务Java SDK 能简化你使用SMN服务的复杂程度。这里向您介绍如何使用Java SDK 并开始调用。

# 环境准备

* 1、Java SDK 适用于JDK 6及以上版本。
* 2、您需要一个华为云账号。

# SDK 获取和安装

##  获取 JAR 包

不论您使用了Eclipse还是IntelliJ作为集成开发环境，您都可以通过导入JAR 包的方式来获取SMN 的Java SDK。<br/>
SMN 服务的JAR 包可以在本项目里获取:[SDK的jar包下载地址](https://github.com/SimpleMessageNotification/smn-sdk-java/tree/master/smn-sdk-java-example/SmnExample/lib)  <br/>
SMN 服务的JAR 包也可以自行打包获取.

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

        // 短信发送服务
        SmsService smsService = new SmsServiceImpl();
        // 设置必要配置对象
        SmnConfiguration smnConfiguration = new SmnConfiguration();
        // 设置DomainName
        smnConfiguration.setDomainName("liuqiangqiang");
        // 设置用户名
        smnConfiguration.setUserName("liuqiangqiang");
        // 设置密码
        smnConfiguration.setPassword("****");
        // 设置访问的地狱
        // 华为云华北区 cn-north-1
        // 华为云华南区 cn-sourth-1
        // 华为华东区 cn-east-2
        smnConfiguration.setRegionId("cn-north-1");
        // 设置配置信息
        smsService.setSmnConfiguration(smnConfiguration);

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
        HttpResponse res = smsService.smsPublish(smsPublishRequest);
        System.out.println(res);

```

# API参考
API或输入参数相关问题，请查阅[帮助中心](http://support.hwclouds.com/smn_dld/index.html)


