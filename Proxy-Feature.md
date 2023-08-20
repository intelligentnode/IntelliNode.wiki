The proxy feature provides a flexible way to establish communication with existing models by leveraging third-party hosts or proxies. This enables flexible control over data flow between your applications and the models.

# Openai Proxies
## Azure AI Service
To direct all OpenAI communication through your Azure tenant, use the following function at the beginning of your application. This ensures that all OpenAI calls go through Azure.
```JS
const { ProxyHelper } = require('intellinode');
ProxyHelper.getInstance().setAzureOpenai(resourceName);
```

If you want to direct specific connections through Azure, you can send the `ProxyHelper` as an object to your calls. <br>
For instance:
```JS
azureProxyHelper = new ProxyHelper();
azureProxyHelper.setAzureOpenai(resourceName);
const chatbot = new Chatbot(apiKey, SupportedChatModels.OPENAI, azureProxyHelper);
```

## Custom Proxies
You can use custom proxies to avoid regional restrictions or connect through free services.
1. Update the URL in the following JSON:
```JS
const openaiProxyJson = {
   "url":"https://api.openai.com",
   "completions":"/v1/completions",
   "chatgpt":"/v1/chat/completions",
   "imagegenerate":"/v1/images/generations",
   "embeddings":"/v1/embeddings" }
```
2. Create a `ProxyHelper` object with the custom JSON:
proxyHelper = new ProxyHelper();
proxyHelper.setOpenaiProxyValues(openaiProxyJson)

3. Update the module to use the proxy.<br>
- Example to update specific service:
```JS
const chatbot = new Chatbot(apiKey, SupportedChatModels.OPENAI, proxyHelper);
```
- Or call below singleton at the beginning of your application, ensuring all Openai connection go through the custom proxy:
```
ProxyHelper.getInstance().setOpenaiProxyValues(openaiProxyJson);
```
Note: Please ensure the proxy service you choose is trusted. Using proxies is your responsibility.

### Clean
To clean the custom proxy on the application level and direct all connections through the official Openai service:
```
ProxyHelper.getInstance().setOriginOpenai();
```
## Multiple Openai Accounts
The current Openai library does not support multiple accounts, which limits the ability to create a scalable solution.
This is resolved with IntelliNode using the proxy feature, you can create different chatbots with different accounts.<br>
Azure account chatbot:
```JS
azureProxyHelper = new ProxyHelper();
azureProxyHelper.setAzureOpenai(resourceName);
const chatbot_azure = new Chatbot(apiKey, SupportedChatModels.OPENAI, azureProxyHelper);
```
Openai account chatbot:
```JS
// account1 key
const chatbot_openai1 = new Chatbot(apiKey1, SupportedChatModels.OPENAI);
// account2 key
const chatbot_openai2 = new Chatbot(apiKey2, SupportedChatModels.OPENAI);
```

