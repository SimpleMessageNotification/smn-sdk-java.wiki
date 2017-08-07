## 使用前配置

## Maven编译sdk

eclipse 右键 pom.xml --> run as --> run configurations --> maven build --> 右键 --> new 

maven goal 里输入如下:

package shade:shade  -Dmaven.test.skip=true

eclipse 开始编译生成jar包

选择 huawei-sdk-smn-0.1.0-BETA-shaded.jar 导入你自己的工程

## 配置properties参数

在自已工程里的配置文件里，配置用户名，密码，domainname等参数

```
SmnConfiguration smnConfiguration = new SmnConfiguration();
smnConfiguration.setFilepath("your.properties");//默认 configure/configuration.properties
```

