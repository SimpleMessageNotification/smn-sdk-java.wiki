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

## topic 操作

### 创建topic

```
CreateTopicRequest createRequest = new CreateTopicRequest();

createRequest.setName("publishMsgWithStruct02");

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(createRequest);

Map<String, Object> res = topicService.createTopic(createRequest);
```

### 删除Topic

```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:publishMsgWithStruct02";

DeleteTopicRequest deleteRequest = new DeleteTopicRequest();

deleteRequest.setTopicUrn(topicUrn);

logger.info(deleteRequest.getRequestUrl());

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(deleteRequest);

Map<String, Object> res = topicService.deleteTopic(deleteRequest);
```

### 查询Topic列表

```
ListTopicsRequest listTopicsRequest = new ListTopicsRequest();

logger.warn(listTopicsRequest.toString());

logger.info(listTopicsRequest.getRequestUrl());

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(listTopicsRequest);

Map<String, Object> res = topicService.listTopics(listTopicsRequest);
```

### 查询Topic详情
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:SmnApi";

QueryTopicDetailRequest queryTopicDetailRequest = new QueryTopicDetailRequest();

queryTopicDetailRequest.setTopicUrn(topicUrn);

logger.warn(queryTopicDetailRequest.toString());

logger.info(queryTopicDetailRequest.getRequestUrl());

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(queryTopicDetailRequest);

Map<String, Object> res = topicService.queryTopicDetail(queryTopicDetailRequest);
```


### 查询Topic属性
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

ListTopicAttributesRequest listTopicAttributesRequest = new ListTopicAttributesRequest();

listTopicAttributesRequest.setTopicUrn(topicUrn);

listTopicAttributesRequest.setAttributesName("access_policy");

logger.info(listTopicAttributesRequest.getRequestUrl());

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(listTopicAttributesRequest);

Map<String, Object> res = topicService.listTopicAttributes(listTopicAttributesRequest);
```

###  更新Topic属性
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

UpdateTopicAttributeRequest updateTopicAttributeRequest = new UpdateTopicAttributeRequest();

updateTopicAttributeRequest.setTopicUrn(topicUrn);
/**
 * Topic attribute have two types currently: access_policy or
 * introduction;other value is invalid
 */
updateTopicAttributeRequest.setAttributesName(AccessPolicyType.ACCESS_POLICY);

/**
* 访问策略组成:访问策略是通过Statement语句来定义的。 一个访问策略可包含一条或多条Statement语句。
* 使用Statement语句可对其他用户或云服务授权对主题操作，包括查询主题订阅者列表、增加主题的发送消息模板、发布消息、修改主题属性、甚至删除该主题等操作。
*/
List<LinkedHashMap<String, Object>> statements = new ArrayList<LinkedHashMap<String, Object>>();

LinkedHashMap<String, Object> singleStatement = new LinkedHashMap<String, Object>();

/**
 * currently effective actions incuded as following:
 * SMN:UpdateTopic,SMN:DeleteTopic,SMN:QueryTopicDetail,
 * SMN:ListTopicAttributes,SMN:UpdateTopicAttribute,
 * SMN:DeleteTopicAttributes,SMN:DeleteTopicAttributeByName,
 * SMN:ListSubscriptionsByTopic,SMN:Subscribe,SMN:Unsubscribe,SMN:Publish.
 */
// action List
List<String> actionList = new ArrayList<String>();

actionList.add("SMN:UpdateTopic");

actionList.add("SMN:DeleteTopic");

actionList.add("SMN:QueryTopicDetail");

actionList.add("SMN:ListTopicAttributes");

actionList.add("SMN:UpdateTopicAttribute");

actionList.add("SMN:DeleteTopicAttributes");

actionList.add("SMN:DeleteTopicAttributeByName");

actionList.add("SMN:ListSubscriptionsByTopic");

actionList.add("SMN:Subscribe");

actionList.add("SMN:Unsubscribe");

actionList.add("SMN:Publish");

singleStatement.put(AccessPolicyConstants.POLICY_ACTION, actionList);

Map<String, List<String>> principal = new LinkedHashMap<String, List<String>>();

List<String> cspPolicy = new ArrayList<String>();

cspPolicy.add("*");

principal.put(AccessPolicyConstants.POLICY_CSP, cspPolicy);

singleStatement.put(AccessPolicyConstants.POLICY_PRINCIPAL, principal);

String uuid = UUID.randomUUID().toString().replace("-", "");
		
singleStatement.put(AccessPolicyConstants.POLICY_STATEMENT_ID, uuid);

singleStatement.put(AccessPolicyConstants.POLICY_EFFECT, AccessPolicyConstants.POLICY_EFFECT_ALLOW);

singleStatement.put(AccessPolicyConstants.POLICY_RESOURCE,
				"urn:smn:regionId:8bad8a40e0f7462f8c1676e3f93a8183:zhaoli");

// 策略里配置statement,可多个,这里以一个为例
statements.add(singleStatement);

LinkedHashMap<String, Object> acessPolicy = new LinkedHashMap<String, Object>();

acessPolicy.put(AccessPolicyConstants.POLICY_ID, AccessPolicyConstants.DEFAULT_POLICY_ID);

acessPolicy.put(AccessPolicyConstants.POLICY_VERSION, AccessPolicyConstants.DEFAULT_VERSION);

acessPolicy.put(AccessPolicyConstants.POLICY_STATEMENT, statements);
// 创建新的access policy,默认的id与version
// 设置 acessPolicy
updateTopicAttributeRequest.setAcessPolicy(acessPolicy);

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(updateTopicAttributeRequest);

Map<String, Object> res = topicService.updateTopicAttribute(updateTopicAttributeRequest);

```
### 删除指定名称的Topic属性

```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

DeleteTopicAttributeByNameRequest deleteTopicAttributeByNameRequest = new DeleteTopicAttributeByNameRequest();

deleteTopicAttributeByNameRequest.setTopicUrn(topicUrn);

deleteTopicAttributeByNameRequest.setAttributesName("access_policy");

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(deleteTopicAttributeByNameRequest);

Map<String, Object> res = topicService.deleteTopicAttributeByName(deleteTopicAttributeByNameRequest);
```

### 删除所有Topic属性
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

DeleteTopicAttributesRequest deleteTopicAttributeRequest = new DeleteTopicAttributesRequest();

deleteTopicAttributeRequest.setTopicUrn(topicUrn);

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(deleteTopicAttributeRequest);

Map<String, Object> res = topicService.deleteTopicAttributes(deleteTopicAttributeRequest);
```

### 更新Topic
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

UpdateTopicRequest updateTopicRequest = new UpdateTopicRequest();

updateTopicRequest.setTopicUrn(topicUrn);

updateTopicRequest.setDisplayName("cragie");
		
TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(updateTopicRequest);

Map<String, Object> res = topicService.updateTopic(updateTopicRequest);
```


## 消息订阅


### 订阅功能

```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

SubcriptionRequest createSubcription = new SubcriptionRequest();

createSubcription.setTopicUrn(topicUrn);

createSubcription.setEndpoint("+861330296xxxx");

createSubcription.setProtocol("sms");

// createSubcription.setEndpoint("97xx0859@qq.com");
// createSubcription.setProtocol("email");

createSubcription.setRemark("api订阅接口测试成功");

SubscriptionService subscriptionService = new SubscriptionServiceImpl();

subscriptionService.setSmnRequest(createSubcription);

logger.warn(createSubcription.getRequestParameterMap().toString());

Map<String, Object> res = subscriptionService.subscribe(createSubcription);
```

### 查询订阅者列表
```
ListSubscriptionsRequest listSubscriptionsRequest = new ListSubscriptionsRequest();

SubscriptionService subscriptionService = new SubscriptionServiceImpl();

subscriptionService.setSmnRequest(listSubscriptionsRequest);

Map<String, Object> res = subscriptionService.listSubscriptions(listSubscriptionsRequest);
```

### 查询指定主题的订阅者列表

```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:SmnApi";

ListSubscriptionsByTopicRequest listSubscriptionsByTopicRequest = new ListSubscriptionsByTopicRequest();

listSubscriptionsByTopicRequest.setTopicUrn(topicUrn);

SubscriptionService subscriptionService = new SubscriptionServiceImpl();

subscriptionService.setSmnRequest(listSubscriptionsByTopicRequest);

Map<String, Object> res = subscriptionService.listSubscriptionsByTopic(listSubscriptionsByTopicRequest);

```

### 取消订阅 

```
String subscriptionUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate:da12dff9f2844278806978d86a36c312";

UnSubcriptionRequest deleteSubcription = new UnSubcriptionRequest();

deleteSubcription.setSubscriptionUrn(subscriptionUrn);

SubscriptionService subscriptionService = new SubscriptionServiceImpl();

subscriptionService.setSmnRequest(deleteSubcription);

logger.warn(deleteSubcription.toString());

Map<String, Object> res = subscriptionService.unsubscribe(deleteSubcription);

```

## 短信发布
### 短信直发

```
String endpoint = "1330296xxxx";

String message = "direct sending msg by qiong";

SmsPublishRequest smsPublishRequest = new SmsPublishRequest();

SmsService smsService = new SmsServiceImpl();

smsPublishRequest.setEndpoint(endpoint);

smsPublishRequest.setMessage(message);

logger.warn(smsPublishRequest.toString());

smsService.setSmnRequest(smsPublishRequest);

Map<String, Object> res = smsService.smsPublish(smsPublishRequest);

```

## 消息模板

### 创建消息模板
```
CreateMessageTemplateRequest createMessageTemplateRequest = new CreateMessageTemplateRequest();

MessageTemplateService messageTemplateService = new MessageTemplateServiceImpl();

createMessageTemplateRequest.setMessageTemplateName("cragie");

String content = "hello {name},hello {word},hello {gingo}";

createMessageTemplateRequest.setContent(content);

createMessageTemplateRequest.setProtocol("sms");// default,sms,http,https,email

logger.warn(createMessageTemplateRequest.toString());

messageTemplateService.setSmnRequest(createMessageTemplateRequest);

Map<String, Object> res = messageTemplateService.createMessageTemplate(createMessageTemplateRequest);
```


### 删除消息模板

```
String messageTemplateId = "b23d85e4db804a88a916b3bb120671fd";

DeleteMessageTemplateRequest deleteMessageTemplateRequest = new DeleteMessageTemplateRequest();

MessageTemplateService messageTemplateService = new MessageTemplateServiceImpl();

deleteMessageTemplateRequest.setMessageTemplateId(messageTemplateId);

logger.warn(deleteMessageTemplateRequest.toString());

messageTemplateService.setSmnRequest(deleteMessageTemplateRequest);

logger.warn(deleteMessageTemplateRequest.getRequestParameterMap().toString());

Map<String, Object> res = messageTemplateService.deleteMessageTemplate(deleteMessageTemplateRequest);

```

### 更新消息模板

```
String messageTemplateId = "350a3937dbfa4f56834c97fd9e475e4e";

UpdateMessageTemplateRequest updateMessageTemplateRequest = new UpdateMessageTemplateRequest();

MessageTemplateService messageTemplateService = new MessageTemplateServiceImpl();

updateMessageTemplateRequest.setMessageTemplateId(messageTemplateId);

String content = "this year is {year},welcom {name} to join the {company} to create new life";

updateMessageTemplateRequest.setContent(content);

logger.warn(updateMessageTemplateRequest.toString());

messageTemplateService.setSmnRequest(updateMessageTemplateRequest);

logger.warn(updateMessageTemplateRequest.getRequestParameterMap().toString());

Map<String, Object> res = messageTemplateService.updateMessageTemplate(updateMessageTemplateRequest);
```

### 查询消息模板列表
```
ListMessageTemplatesRequest listMessageTemplatesRequest = new ListMessageTemplatesRequest();

MessageTemplateService messageTemplateService = new MessageTemplateServiceImpl();

listMessageTemplatesRequest.setMessageTemplateName("createMessageTemplate");

listMessageTemplatesRequest.setLimit(10);

logger.warn(listMessageTemplatesRequest.toString());

messageTemplateService.setSmnRequest(listMessageTemplatesRequest);

Map<String, Object> res = messageTemplateService.listMessageTemplates(listMessageTemplatesRequest);

```


### 查询消息模板详情

```
String messageTemplateId = "53013641b66d4ce4888b27f68e64bea3";

QueryMessageTemplateDetailRequest queryMessageTemplateDetailRequest = new QueryMessageTemplateDetailRequest();

MessageTemplateService messageTemplateService = new MessageTemplateServiceImpl();

queryMessageTemplateDetailRequest.setMessageTemplateId(messageTemplateId);

logger.warn(queryMessageTemplateDetailRequest.toString());

messageTemplateService.setSmnRequest(queryMessageTemplateDetailRequest);

Map<String, Object> res = messageTemplateService.queryMsgTemplateDetail(queryMessageTemplateDetailRequest);

```

## 发布消息

### 消息发布 
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:SmnApi";

PublishMsgRequest publishMsgRequest = new PublishMsgRequest();

publishMsgRequest.setTopicUrn(topicUrn);

Map<String, Object> structMsgMap = new HashMap<String, Object>();

structMsgMap.put("default", "hello 2017,welcome struct test");

structMsgMap.put("sms", "hello 2017,welcome struct test");

structMsgMap.put("http", "hello 2017,welcome struct test");

structMsgMap.put("https", "hello 2017,welcome struct test");

structMsgMap.put("email", "hello 2017,welcome struct test");

JSONObject jsonObject = new JSONObject(structMsgMap);


publishMsgRequest.setMessageStructure(jsonObject.toJSONString());
		
PublishService publishService = new PublishServiceImpl();

publishService.setSmnRequest(publishMsgRequest);

Map<String, Object> res = publishService.publish(publishMsgRequest);
```
### 使用消息模板方式的消息发布
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

PublishMsgRequest publishMsgRequest = new PublishMsgRequest();

publishMsgRequest.setTopicUrn(topicUrn);

publishMsgRequest.setMessageTemplateName("createMessageTemplate");

Map<String, Object> tagsMap = new HashMap<String, Object>();

tagsMap.put("year", "2017");

tagsMap.put("name", "qiong");

tagsMap.put("company", "huawei");

publishMsgRequest.setTags(tagsMap);

publishMsgRequest.setSubject("publish msg with template");

PublishService publishService = new PublishServiceImpl();

publishService.setSmnRequest(publishMsgRequest);

logger.warn(publishMsgRequest.getRequestParameterMap().toString());

Map<String, Object> res = publishService.publish(publishMsgRequest);
```


### 使用消息结构体方式的消息发布

```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:SmnApi";

PublishMsgRequest publishMsgRequest = new PublishMsgRequest();

publishMsgRequest.setTopicUrn(topicUrn);

Map<String, Object> structMsgMap = new HashMap<String, Object>();

structMsgMap.put("default", "hello 2017,welcome struct test");

structMsgMap.put("sms", "hello 2017,welcome struct test");

structMsgMap.put("http", "hello 2017,welcome struct test");

structMsgMap.put("https", "hello 2017,welcome struct test");

structMsgMap.put("email", "hello 2017,welcome struct test");

JSONObject jsonObject = new JSONObject(structMsgMap);

publishMsgRequest.setMessageStructure(jsonObject.toJSONString());

PublishService publishService = new PublishServiceImpl();

publishService.setSmnRequest(publishMsgRequest);

Map<String, Object> res = publishService.publish(publishMsgRequest);

```


