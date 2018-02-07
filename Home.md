# :o:重要提醒 
smn-sdk-java已全面升级到更灵活体验更好的2.0，欢迎使用[smn-sdk-java2.0](https://github.com/SimpleMessageNotification/smn-sdk-java2.0)

# Java SDK 使用说明

欢迎使用SMN服务Java SDK。SMN服务Java SDK 能简化你使用SMN服务的复杂程度。这里向您介绍如何使用Java SDK 并开始调用。

# 环境准备

* 1、Java SDK 适用于JDK 7及以上版本。
* 2、您需要一个华为云账号。

# SDK 获取和安装

##  获取 JAR 包
* SMN 服务的JAR 包可以在本项目里获取:[SDK的jar包下载地址](https://github.com/SimpleMessageNotification/smn-sdk-java/raw/master/smn-sdk-java-example/lib/cloud-java-sdk-smn-1.0.0.jar)  
* SMN 服务所需的依赖包可以在本项目里获取:[SDK的依赖包下载地址](https://github.com/SimpleMessageNotification/smn-sdk-java/tree/master/smn-sdk-java-example/lib)   
* SMN 服务的JAR 包也可以自行打包获取.  

## 引入JAR包
### 方式一：在maven项目中引入
以1.0.0版本的SDK包为例(您可以参考smn-sdk-java-example项目中pom.xml文件)  
1、将jar放入您的项目中。  
2、在pom文件中配置依赖项：
```
<dependency>
    <groupId>smn</groupId>
    <artifactId>cloud-java-sdk-smn</artifactId>
    <version>1.0.0</version>
    <scope>system</scope>
    <systemPath>${project.basedir}/lib/cloud-java-sdk-smn-1.0.0.jar</systemPath>
</dependency>
``` 
### 方式二：在集成开发环境（IDE）中导入JAR包  
* 在Eclipse中，依次选择菜单：工程-> Properties -> Java Build Path -> Add JARs。导入SDK的JAR文件。  
* 在IntelliJ IDEA中，依次选择菜单： File -> Project Structure -> Modules -> Dependencies -> "+" -> "Jars or directories"  

# 开始使用  
以下这个代码示例向您展示了调用SMN服务SDK 的 3 个主要步骤：  
* 1、创建服务实例(以下代码示例给您展示使用华为云账号名、密码方式创建)  
* 2、设置配置对象和请求对象  
* 3、发送请求并处理  

## 发送短信样例 
```
       // 设置用户名、密码、DomainName、访问的区域(比如cn-north-1)，
       // 请将以下参数设置为您自己的参数
        CloudAccount cloudAccount = new CloudAccount(
                "YourAccountUserName",
                "YourAccountPassword",
                "YourAccountDomainName",
                "YourRegionId");
       // CloudAccount和SmnClient只需初始化一次，单例实现即可
        SmnClient smnClient = cloudAccount.getSmnClient();

        // 构造请求对象
        SmsPublishRequest smsPublishRequest = new SmsPublishRequest();
        // 发送手机号码 号码格式 (+)(国家码)(手机号码)
        String phone = "+86185*****669";
        // 短信内容
        String message = "您的验证码是:1234，请查收";
        // 短信签名,需要在消息通知服务的自助页面申请签名，申请办理时间约2天
        String signId = "6be340e91e52********7e6709104";

        // 设置手机号码
        smsPublishRequest.setEndpoint(phone);
        // 设置短信内容，短信内容中不要出现【】或者[]
        smsPublishRequest.setMessage(message);
        // 设置短信签名
        smsPublishRequest.setSignId(signId);

        // 发送短信
        try {
           HttpResponse res = smnClient.smsPublish(smsPublishRequest);
           System.out.println(res);
        } catch (Exception e) {
             e.printStackTrace();
        }

```

## 以AK/SK访问密钥方式创建服务实例  
```
        // aksk authentication
        CloudAccount cloudAccount = new CloudAccount(
        "Access key id",
        "Secret access key",
        "YourRegionId");
        // CloudAccount和SmnClient只需初始化一次，单例实现即可
        SmnClient smnClient = cloudAccount.getSmnClient();
```
## http参数设置和使用代理  
以下这个代码示例向您展示了如何自定义设置http参数和使用代理：
* 1、 创建ClientConfiguration并设置相应参数  
* 2、 创建服务实例并设置ClientConfiguration  

```
       //如果需要自定义http参数或者使用代理，可以实例化ClientConfiguration并设置相关参数，
       // 然后按以下方式实例化CloudAccount
        ClientConfiguration clientConfiguration = new ClientConfiguration();
       //代理设置，不使用代理可以不设置
        clientConfiguration.setProxyHost("******");
        clientConfiguration.setProxyPort(8080);
        clientConfiguration.setProxyUserName("******");
        clientConfiguration.setProxyPassword("******");
        // 单位毫秒
        clientConfiguration.setConnectTimeOut(30000);
        clientConfiguration.setSocketTimeOut(30000);
        // 创建CloudAccount， 并设置 clientConfiguration
        CloudAccount cloudAccount = new CloudAccount("YourAccountUserName",
                "YourAccountPassword", "YourAccountDomainName",
                "YourRegionId", clientConfiguration);

        // 以AKSK方式创建CloudAccount， 并设置 clientConfiguration方式如下
        // CloudAccount cloudAccount = new CloudAccount( "Access key id", 
        // "Secret access key", "YourRegionId", 
        // clientConfiguration);

       // CloudAccount和SmnClient只需初始化一次，单例实现即可
        SmnClient smnClient = cloudAccount.getSmnClient();
```

# CloudAccount参数说明
请查阅消息通知服务SDK JAVA开发指南[开始使用](http://support.huaweicloud.com/devg-smn-sdk/zh-cn_topic_0085053551.html)章节
# API参考
API或输入参数相关问题，请查阅[API文档](http://support.hwclouds.com/api-smn/zh-cn_topic_0036017317.html)


