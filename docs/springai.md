# Spring AI 集成指南

## Agent 架构说明

在您的项目中，Spring AI 与自定义 Agent 架构的集成关系如下：

### 核心组件对照表

| 类别 | 类名 | 说明 |
|------|------|------|
| **自定义 Agent** | `AgentRuntime` | 您项目的主 Agent 引擎 |
| **执行器** | `ReActExecutor` | ReAct 模式执行器 |
| **Spring AI 集成** | `SpringAiProvider` | 使用 Spring AI ChatClient 的适配器 |
| **Spring AI 核心** | `ChatClient` | Spring AI 的对话客户端（非 Agent 类） |

### 关键点

- **Spring AI 框架本身没有专门的 Agent 类**
- **Agent 功能是通过 `ChatClient` + `Tools` + `Advisors` 组合实现的**
- **您的项目有自己的 Agent 架构（`AgentRuntime`），只是使用 Spring AI 作为 LLM 提供者**

## Spring AI 核心概念

### 1. ChatClient - 对话客户端

Spring AI 的核心是对话客户端，用于与大语言模型进行交互：

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(new SimpleLoggerAdvisor())
    .build();

String response = chatClient.prompt()
    .user("你的问题")
    .call()
    .content();
```

### 2. Tools - 工具调用

通过工具回调机制，让 LLM 能够调用外部工具：

```java
List<ToolCallback> tools = createToolCallbacks(toolDefinitions);

String response = chatClient.prompt()
    .user("执行某个任务")
    .tools(tools)
    .call()
    .content();
```

### 3. Advisors - 建议器

Advisors 提供额外的功能增强，如日志记录、重试等：

```java
ChatClient chatClient = ChatClient.builder(chatModel)
    .defaultAdvisors(
        new SimpleLoggerAdvisor(),
        new RetryAdvisor()
    )
    .build();
```

## 项目中的集成方式

### SpringAiProvider 适配器

您的项目通过 `SpringAiProvider` 将 Spring AI 集成到现有的 LLM 提供者接口中：

```java
@Component
public class SpringAiProvider implements LLMProvider {
    
    private final SpringAiModelManager modelManager;
    
    @Override
    public LLMResponse chat(List<Message> messages, List<ToolDefinition> tools, 
                            String model, Map<String, Object> options) {
        // 获取 Spring AI 的 ChatModel
        ChatModel chatModel = modelManager.getChatModel(model);
        
        // 构建 ChatClient
        ChatClient chatClient = ChatClient.builder(chatModel)
                .defaultAdvisors(new SimpleLoggerAdvisor())
                .build();
        
        // 转换消息格式
        List<org.springframework.ai.chat.messages.Message> springAiMessages = 
            convertMessages(messages);
        
        // 执行对话
        ChatClient.ChatClientRequestSpec spec = chatClient.prompt()
                .messages(springAiMessages);
        
        // 添加工具支持
        if (tools != null && !tools.isEmpty()) {
            List<ToolCallback> toolCallbacks = createToolCallbacks(tools);
            spec = spec.tools(toolCallbacks);
        }
        
        // 获取响应
        ChatResponse response = spec.call().chatResponse();
        return convertToLLMResponse(response);
    }
}
```

### 消息转换

由于 Spring AI 使用自己的消息格式，需要进行转换：

```java
private org.springframework.ai.chat.messages.Message convertMessage(Message original) {
    String role = original.getRole();
    String content = original.getContent();
    
    return switch (role.toLowerCase()) {
        case "user" -> new UserMessage(content);
        case "assistant" -> new AssistantMessage(content);
        case "system" -> new SystemMessage(content);
        case "tool" -> new ToolResponseMessage(...);
        default -> throw new IllegalArgumentException("Unknown role: " + role);
    };
}
```

## 构建复杂 Agent

如果您想使用 Spring AI 构建更复杂的 Agent，可以参考以下模式：

### 1. 多轮对话 Agent

```java
ChatClient agent = ChatClient.builder(chatModel).build();

List<Message> conversationHistory = new ArrayList<>();

// 第一轮
conversationHistory.add(new UserMessage("第一个问题"));
String response1 = agent.prompt()
    .messages(conversationHistory)
    .call()
    .content();
conversationHistory.add(new AssistantMessage(response1));

// 第二轮
conversationHistory.add(new UserMessage("第二个问题"));
String response2 = agent.prompt()
    .messages(conversationHistory)
    .call()
    .content();
```

### 2. 带工具的 Agent

```java
ChatClient agent = ChatClient.builder(chatModel).build();

// 定义工具
ToolCallback searchTool = new SearchToolCallback();
ToolCallback fileTool = new FileToolCallback();

// 执行带工具的对话
String response = agent.prompt()
    .user("帮我搜索并保存文件")
    .tools(searchTool, fileTool)
    .call()
    .content();
```

### 3. 流式响应 Agent

```java
ChatClient agent = ChatClient.builder(chatModel).build();

Flux<String> stream = agent.prompt()
    .user("生成长文本")
    .stream()
    .content();

stream.subscribe(chunk -> {
    System.out.print(chunk);
});
```

## 配置示例

### application.yml 配置

```yaml
spring:
  ai:
    # OpenAI 配置
    openai:
      api-key: ${OPENAI_API_KEY}
      base-url: https://api.openai.com/v1
      chat:
        options:
          model: gpt-4o
          temperature: 0.7
          max-tokens: 16384
    
    # DashScope (阿里云通义千问) 配置
    dashscope:
      api-key: ${DASHSCOPE_API_KEY}
      base-url: https://dashscope.aliyuncs.com/compatible-mode/v1
      chat:
        options:
          model: qwen-plus
          temperature: 0.7
          max-tokens: 16384
```

### Maven 依赖

```xml
<!-- Spring AI OpenAI -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-openai</artifactId>
    <version>${spring-ai.version}</version>
</dependency>

<!-- Spring AI DashScope -->
<dependency>
    <groupId>org.springframework.ai</groupId>
    <artifactId>spring-ai-starter-model-dashscope</artifactId>
    <version>${spring-ai.version}</version>
</dependency>
```

## 最佳实践

1. **使用 ChatClient 而非直接调用 ChatModel**
   - ChatClient 提供了更高级的 API
   - 支持链式调用和流畅的编程体验

2. **合理使用 Advisors**
   - `SimpleLoggerAdvisor`: 用于调试和日志记录
   - 可以自定义 Advisor 实现缓存、重试等功能

3. **工具调用的错误处理**
   - 确保工具回调有完善的异常处理
   - 返回友好的错误信息给 LLM

4. **消息格式转换**
   - 在项目内部使用统一的消息格式
   - 在与 Spring AI 交互时进行转换

5. **会话管理**
   - 使用 `SessionManager` 管理对话历史
   - 注意控制上下文长度，避免超出模型限制

## Spring AI 功能调用时机

Spring AI 功能采用 **启动初始化 + 请求驱动** 的模式，具体时机如下：

### 1. 应用启动时（自动初始化）

在 `JClawConfig` 的 `@PostConstruct` 阶段：

```
JClawConfig.init()
  └─ initializeSpringAiModels()
       └─ springAiProviderFactory.initializeFromConfig(config)
            └─ SpringAiProviderFactory.registerModelsFromConfig()
                 ├─ 遍历 config.getModels().getDefinitions()
                 ├─ 解析 apiKey / apiBase
                 └─ modelManager.registerModel(name, provider, key, base)
                      └─ 创建 OpenAiChatModel 存入 chatModels ConcurrentHashMap
```

在创建 `LLMProvider` 时，**优先使用 `SpringAiProvider`**，不可用时才降级到 `HTTPProvider`：

```
JClawConfig.createProvider(config)
  ├─ 优先: springAiProviderFactory.hasModel(defaultModel)?
  │    └─ springAiProviderFactory.createDefaultProvider()
  │         └─ new SpringAiProvider(modelManager, modelName, providerName)
  └─ 降级: new HTTPProvider(apiKey, apiBase)
```

### 2. 用户发消息时（被动调用）

所有用户消息最终都会经过 `SpringAiProvider.chat()` / `chatStream()` 来调用 LLM，有 4 条入口路径：

#### 路径 A - REST API 调用

```
POST /api/chat  {message, sessionId}
  └─ ChatController.chat()
       └─ agentRuntime.processDirect(message, sessionId)
            └─ messageRouter.route(message)
                 └─ MessageRouter.routeUser()
                      └─ comps.reActExecutor.execute(messages, sessionKey)
                           └─ ReActExecutor.execute()
                                └─ ReActExecutor.executeLoop()
                                     └─ callLLM(messages)
                                          └─ provider.chat(messages, toolDefs, model, options)
                                               └─ SpringAiProvider.chat()
                                                    └─ ChatClient.builder(chatModel).build()
                                                         └─ spec.call().chatResponse()
```

#### 路径 B - SSE 流式调用

```
POST /api/chat/stream  {message, sessionId}
  └─ ChatController.chatStream()
       └─ agentRuntime.processDirectStream(message, images, sessionId, callback)
            └─ MessageRouter (内联逻辑)
                 └─ comps.reActExecutor.executeStream(messages, sessionKey, callback)
                      └─ ReActExecutor.executeStream()
                           └─ executeLoop()
                                └─ callLLMStream(messages, callback)
                                     └─ provider.chatStream(messages, toolDefs, model, options, callback)
                                          └─ SpringAiProvider.chatStream()
                                               └─ ChatClient...spec.stream().chatResponse()
                                                    └─ Flux<ChatResponse> → callback.onChunk()
```

#### 路径 C - 消息通道（飞书 / Telegram / Discord / 微信 / CLI）

```
外部消息 → ChannelManager → MessageBus.publishInbound()
  └─ AgentRuntime.run() 主循环
       └─ bus.consumeInbound() → messageRouter.route(message)
            └─ 同路径 A / B 后续流程 → SpringAiProvider.chat/chatStream()
```

#### 路径 D - 定时任务

```
CronService (Quartz Scheduler) → 触发 Job
  └─ agentRuntime.processDirectWithChannel(content, sessionKey, channel, to)
       └─ messageRouter.route(message)
            └─ 同路径 A 后续流程 → SpringAiProvider.chat()
```

### 3. 组件角色说明

| 类 | 注解 | 角色 |
|----|------|------|
| `SpringAiModelManager` | `@Component` | 管理 ChatModel 实例的注册和查找 |
| `SpringAiProviderFactory` | `@Component` | 从 Config 初始化模型注册，创建 SpringAiProvider |
| `SpringAiProvider` | 无注解（手动 new） | 实现 `LLMProvider` 接口，封装 Spring AI ChatClient，替代 HTTPProvider |
| `ToolAdapter` | `@Component` | 将 jclaw 的 `Tool` 适配为 Spring AI 的 `ToolCallback` |
| `SpringAiChatService` | `@Service` | 独立服务类，提供 chat()/chatStream()，**当前无调用者，属于备用** |

### 4. 注意事项

- **SpringAiProvider** 是实际在用的 Spring AI 封装层，通过 `LLMProvider` 接口集成到现有的 `AgentRuntime` / `ReActExecutor` 架构中
- **ToolAdapter** 当前在 `SpringAiProvider` 中使用 `NoOpToolCallback` 空实现，实际工具执行仍通过 `ReActExecutor` 的 `toolRegistry`
- **SpringAiChatService** 提供了完整的对话能力，但尚未被业务代码引用，预留给未来直接使用
- 模型注册是**启动时一次性**的，从 Config 读取所有模型定义后创建对应的 `OpenAiChatModel`

## 参考资源

- [Spring AI 官方文档](https://docs.spring.io/spring-ai/reference/)
- [Spring AI ChatClient 指南](https://docs.spring.io/spring-ai/reference/api/chatclient.html)
- [Spring AI Function Calling](https://docs.spring.io/spring-ai/reference/api/tools.html)
