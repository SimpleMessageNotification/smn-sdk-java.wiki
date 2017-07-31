## configure before using

## Maven compile smn sdk

eclipse then right click pom.xml --> run as --> run configurations --> maven build --> right click --> new 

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

## topic operations

### create topic 

```
CreateTopicRequest createRequest = new CreateTopicRequest();

createRequest.setName("publishMsgWithStruct02");

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(createRequest);

Map<String, Object> res = topicService.createTopic(createRequest);
```

### delete topic

```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:publishMsgWithStruct02";

DeleteTopicRequest deleteRequest = new DeleteTopicRequest();

deleteRequest.setTopicUrn(topicUrn);

logger.info(deleteRequest.getRequestUrl());

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(deleteRequest);

Map<String, Object> res = topicService.deleteTopic(deleteRequest);
```

### list topics

```
ListTopicsRequest listTopicsRequest = new ListTopicsRequest();

logger.warn(listTopicsRequest.toString());

logger.info(listTopicsRequest.getRequestUrl());

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(listTopicsRequest);

Map<String, Object> res = topicService.listTopics(listTopicsRequest);
```

### query topic detail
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


### list topic attributes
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

###  update topic attributes
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

UpdateTopicAttributeRequest updateTopicAttributeRequest = new UpdateTopicAttributeRequest();

updateTopicAttributeRequest.setTopicUrn(topicUrn);
/**
 * Topic attribute have two types currently: access_policy or
 * introduction;other value is invalid
 */
updateTopicAttributeRequest.setAttributesName(AccessPolicyType.ACCESS_POLICY);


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

// configure policy statement,can be multiple,here take one as exmaple
statements.add(singleStatement);

LinkedHashMap<String, Object> acessPolicy = new LinkedHashMap<String, Object>();

acessPolicy.put(AccessPolicyConstants.POLICY_ID, AccessPolicyConstants.DEFAULT_POLICY_ID);

acessPolicy.put(AccessPolicyConstants.POLICY_VERSION, AccessPolicyConstants.DEFAULT_VERSION);

acessPolicy.put(AccessPolicyConstants.POLICY_STATEMENT, statements);
// create new access policy,default id and default version
// setting acessPolicy
updateTopicAttributeRequest.setAcessPolicy(acessPolicy);

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(updateTopicAttributeRequest);

Map<String, Object> res = topicService.updateTopicAttribute(updateTopicAttributeRequest);

```
### delete topic attribute by name
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

DeleteTopicAttributeByNameRequest deleteTopicAttributeByNameRequest = new DeleteTopicAttributeByNameRequest();

deleteTopicAttributeByNameRequest.setTopicUrn(topicUrn);

deleteTopicAttributeByNameRequest.setAttributesName("access_policy");

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(deleteTopicAttributeByNameRequest);

Map<String, Object> res = topicService.deleteTopicAttributeByName(deleteTopicAttributeByNameRequest);
```

### delete all topic attributes
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

DeleteTopicAttributesRequest deleteTopicAttributeRequest = new DeleteTopicAttributesRequest();

deleteTopicAttributeRequest.setTopicUrn(topicUrn);

TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(deleteTopicAttributeRequest);

Map<String, Object> res = topicService.deleteTopicAttributes(deleteTopicAttributeRequest);
```

### update topic
```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

UpdateTopicRequest updateTopicRequest = new UpdateTopicRequest();

updateTopicRequest.setTopicUrn(topicUrn);

updateTopicRequest.setDisplayName("cragie");
		
TopicService topicService = new TopicServiceImpl();

topicService.setSmnRequest(updateTopicRequest);

Map<String, Object> res = topicService.updateTopic(updateTopicRequest);
```


## message subscribe


### subscribe

```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate";

SubcriptionRequest createSubcription = new SubcriptionRequest();

createSubcription.setTopicUrn(topicUrn);

createSubcription.setEndpoint("+8613302965216");

createSubcription.setProtocol("sms");

// createSubcription.setEndpoint("97xx0859@qq.com");
// createSubcription.setProtocol("email");

createSubcription.setRemark("api订阅接口测试成功");

SubscriptionService subscriptionService = new SubscriptionServiceImpl();

subscriptionService.setSmnRequest(createSubcription);

logger.warn(createSubcription.getRequestParameterMap().toString());

Map<String, Object> res = subscriptionService.subscribe(createSubcription);
```

### list subscriptions 
```
ListSubscriptionsRequest listSubscriptionsRequest = new ListSubscriptionsRequest();

SubscriptionService subscriptionService = new SubscriptionServiceImpl();

subscriptionService.setSmnRequest(listSubscriptionsRequest);

Map<String, Object> res = subscriptionService.listSubscriptions(listSubscriptionsRequest);
```

### list subscriptions by topic

```
String topicUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:SmnApi";

ListSubscriptionsByTopicRequest listSubscriptionsByTopicRequest = new ListSubscriptionsByTopicRequest();

listSubscriptionsByTopicRequest.setTopicUrn(topicUrn);

SubscriptionService subscriptionService = new SubscriptionServiceImpl();

subscriptionService.setSmnRequest(listSubscriptionsByTopicRequest);

Map<String, Object> res = subscriptionService.listSubscriptionsByTopic(listSubscriptionsByTopicRequest);

```

### unsubscribe

```
String subscriptionUrn = "urn:smn:cn-north-1:cffe4fc4c9a54219b60dbaf7b586e132:createMessageTemplate:da12dff9f2844278806978d86a36c312";

UnSubcriptionRequest deleteSubcription = new UnSubcriptionRequest();

deleteSubcription.setSubscriptionUrn(subscriptionUrn);

SubscriptionService subscriptionService = new SubscriptionServiceImpl();

subscriptionService.setSmnRequest(deleteSubcription);

logger.warn(deleteSubcription.toString());

Map<String, Object> res = subscriptionService.unsubscribe(deleteSubcription);

```

## sms publish
### send sms directly

```
String endpoint = "13302965216";

String message = "direct sending msg by qiong";

SmsPublishRequest smsPublishRequest = new SmsPublishRequest();

SmsService smsService = new SmsServiceImpl();

smsPublishRequest.setEndpoint(endpoint);

smsPublishRequest.setMessage(message);

logger.warn(smsPublishRequest.toString());

smsService.setSmnRequest(smsPublishRequest);

Map<String, Object> res = smsService.smsPublish(smsPublishRequest);

```

## message template

### create message template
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


### delete message template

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

### update template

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

### list message templates
```
ListMessageTemplatesRequest listMessageTemplatesRequest = new ListMessageTemplatesRequest();

MessageTemplateService messageTemplateService = new MessageTemplateServiceImpl();

listMessageTemplatesRequest.setMessageTemplateName("createMessageTemplate");

listMessageTemplatesRequest.setLimit(10);

logger.warn(listMessageTemplatesRequest.toString());

messageTemplateService.setSmnRequest(listMessageTemplatesRequest);

Map<String, Object> res = messageTemplateService.listMessageTemplates(listMessageTemplatesRequest);

```


### query message template details

```
String messageTemplateId = "53013641b66d4ce4888b27f68e64bea3";

QueryMessageTemplateDetailRequest queryMessageTemplateDetailRequest = new QueryMessageTemplateDetailRequest();

MessageTemplateService messageTemplateService = new MessageTemplateServiceImpl();

queryMessageTemplateDetailRequest.setMessageTemplateId(messageTemplateId);

logger.warn(queryMessageTemplateDetailRequest.toString());

messageTemplateService.setSmnRequest(queryMessageTemplateDetailRequest);

Map<String, Object> res = messageTemplateService.queryMsgTemplateDetail(queryMessageTemplateDetailRequest);

```

## publish message

### publish message simply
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
### publish message with template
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


### publish message with struct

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

