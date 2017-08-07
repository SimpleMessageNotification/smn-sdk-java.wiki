## configure before using

## Maven compile smn sdk

eclipse right click pom.xml --> run as --> run configurations --> maven build --> right click --> new 

in the panel maven goal input:

package shade:shade  -Dmaven.test.skip=true

eclipse starting to compiling the jar

select huawei-sdk-smn-0.1.0-BETA-shaded.jar and import into your own project

## configure essential properties parameters


in your properties,configure tenant_name ,user name ,password and so on

you can custom your own properties as following:
```
SmnConfiguration smnConfiguration = new SmnConfiguration();
smnConfiguration.setFilepath("your.properties");//默认 configure/configuration.properties
```

# setting the project
First of all ,you should config a property file.In the file the user name and password section must be set so you own can acess the IAM to get token ,which allows you the privillege to perform the operation with the topics,the templates and so on

## configure before using 

### initialize the username ,password and regionname etc.

```
SmnConfiguration smnConfiguration = new SmnConfiguration();
smnConfiguration.setFilepath("configure/configuration.properties");
```
