## 使用前配置

## Maven编译sdk

eclipse 右键 pom.xml --> run as --> run configurations --> maven build --> 右键 --> new 

maven goal 里输入如下:

package  -Dmaven.test.skip=true

eclipse 开始编译生成jar包

选择 编译生成的jar 导入你自己的工程

## 配置properties参数

在自已工程里的配置文件里，配置用户名，密码，domainname,endpoint等参数

```
SmnConfiguration smnConfiguration = new SmnConfiguration();
smnConfiguration.setFilepath("your.properties");//默认 configure/configuration.properties
```

```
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

