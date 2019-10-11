# 安卓应用手机号一键登录接入文档
## 权限配置
将技能Id提供给内部接口人，由接口人帮忙配置相关权限；待权限配置完成后，即可在线下调试模式生效（用于技能真机测试）；
提交技能进行审核和上线（预计需要2～3个工作日）；即可完成线上技能权限配置。


## 交互模型
 
![](https://agroup-bos.cdn.bcebos.com/99ce8f80846998b259a85beabfb66a1210b82ab4)

## 触发登录流程
linkClicked 链接：
http://{{botId}}/path?openbot=true&request={\"query\":{\"type\":\"TEXT\",\"original\":\"手机号授权\",\"rewritten\":\"手机号授权\"},\"dialogState\":\"COMPLETED\",\"intents\":[{\"name\":\"AskForPermissionsConsentRequired\",\"score\":100,\"confirmationStatus\":\"NONE\",\"slots\":{\"permission\":{\"name\":\"permission\",\"value\":\"READ::USER:PHONE\",\"values\":[\"READ::USER:PHONE\"],\"score\":0,\"confirmationStatus\":\"NONE\"}}}]}

注意：{{botId}}替换为自己的技能Id

app上报linkClicked方法：
![](https://agroup-bos.cdn.bcebos.com/6468f34653485b875a6834d209ea1c0243c955a6)

![](https://agroup-bos.cdn.bcebos.com/4d4c7e94d64ccbb58cecbf7949ee1a20b79610bb)

触发登录后，后续流程由DuerOS代理，应用只需要根据授权结果进行响应处理即可。


## 结果响应
### 百度账号下未绑定手机号(或其它异常情况)
应用将收到授权失败的Intent，应用需展示自己的登录页面（或根据需求做其它操作）;Intent格式如下：

	{
	    "intent": {
	        "name" : "NotifyGrantStatus",
	        "slots":[
	            {
	                "name" : "grantResult",
	                "value": "FAIL"
	            },
	            {
	                "name" : "apiAccessToken",
	                "value": ""
	            }
	        ]
	    }
	}

### 用户点击“切换账号”按钮
应用将收到授权拒绝的Intent，应用需展示自己的登录页面（或根据需求做其它操作），Intent格式如下：

	{
	    "intent": {
	        "name" : "NotifyGrantStatus",
	        "slots":[
	            {
	                "name" : "grantResult",
	                "value": "REJECT"
	            },
	            {
	                "name" : "apiAccessToken",
	                "value": ""
	            }
	        ]
	    }
	}








### 用户点击“授权登录”按钮
应用将收到授权成功的Intent，授权成功Intent如下：

	{
	    "intent": {
	        "name" : "NotifyGrantStatus",
	        "slots":[
	            {
	                "name" : "grantResult",
	                "value": "SUCCESS"
	            },
	            {
	                "name" : "apiAccessToken",
	                "value": "{{STRING}}"
	            }
	        ]
	    }
	}

应用在收到授权成功的指令后，需调用接口获取手机号做后续处理。



#### 接口定义

|Method|Head|URL|
|---|---|---|
|GET|Authorization: Bearer {{apiAccessToken}}|https://xiaodu.baidu.com/saiya/v1/user/phone|

#### 接口返回示例
	{
	    "status": {{INT32}},
	    "msg":{{STRING}},
	    "data":{
	        "phone" : "15600000000"
	    }
	}
#### 说明
为确保安全性，同一个apiAccessToken，在首次被访问后，在3分钟内，至多还允许访问1次。


