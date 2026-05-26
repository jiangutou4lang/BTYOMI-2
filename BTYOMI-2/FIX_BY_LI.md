AI 推荐功能 API 接入与格式控制变更记录
修复时间：2026-05-26
修复目的
实现火山方舟大模型 API 完整接入，完成用户问卷结构化数据到自然语言的自动转换，强制 AI 返回固定格式的 JSON 结果，解决所有 ArkTS 严格类型检查错误，使 AI 智能汽车推荐功能正常可用。
修复内容
1. features/service/src/main/ets/service/AICarRecommendService.ts

   问题：未实现火山方舟 API 调用逻辑，缺少网络请求、响应处理和错误拦截机制

   解决方案：使用 HarmonyOS 官方@ohos.net.http模块实现完整的 API 调用流程，添加三级错误拦截机制

    typescript
   运行
   // 火山方舟API配置（华北2地域）
   private readonly AI_API_URL = 'https://ark.cn-beijing.volces.com/api/v3/chat/completions';

   private readonly API_KEY = 'ark-5a920e71-a107-4956-99ca-c090c52a7811-5efaf';

   private readonly MODEL_ID = 'doubao-seed-2-0-lite-260215';

// 调用火山方舟API

const httpRequest = http.createHttp();

const response = await httpRequest.request(this.AI_API_URL, {

method: http.RequestMethod.POST,

header: {

'Content-Type': 'application/json',

'Authorization': `Bearer ${this.API_KEY}`
},

extraData: JSON.stringify(request)
});

httpRequest.destroy();

// 三级错误拦截

if (response.responseCode !== 200) {

throw new Error(`API请求失败: ${response.responseCode}，服务器返回: ${response.result}`);
}

const aiResponse: VolcengineResponse = JSON.parse(response.result as string);

if (aiResponse.error) {

throw new Error(`API错误: ${aiResponse.error.message}`);
}

if (!aiResponse.choices || aiResponse.choices.length === 0) {

throw new Error('API返回空结果');
}


2. features/service/src/main/ets/service/AICarRecommendService.ts

    问题：用户在问卷中选择的是结构化数据（数值、选项值），无法直接发送给大模型

    解决方案：实现结构化数据到自然语言的自动转换，生成符合大模型输入习惯的用户提示词

   typescript
   运行
   // 构建用户提示词
   const userPrompt = `我的购车需求：
- 预算：${preferences.budgetMin / 10000}-${preferences.budgetMax / 10000}万
- 期望续航：${preferences.rangeRequirement}公里以上
- 车型偏好：${preferences.bodyType === 'any' ? '不限' : preferences.bodyType}
- 动力类型偏好：${preferences.powerType === 'any' ? '不限' : preferences.powerType}
- 其他需求：${preferences.naturalLanguageDescription || '无特殊要求'}

请根据以上需求推荐3款最合适的新能源汽车。`;

注意：将预算单位从 "分" 转换为 "万"，将any值转换为 "不限"，提升 AI 理解准确性

3. features/service/src/main/ets/service/AICarRecommendService.ts

   问题：AI 可能返回非 JSON 格式或包含额外说明文字，导致解析失败
 
   解决方案：通过严格的系统提示词强制 AI 输出格式，移除不兼容的response_format参数

    typescript
   运行
   const systemPrompt = `你是一位专业的汽车推荐顾问。请根据用户提供的购车需求，推荐3款最合适的新能源汽车。

⚠️ 严格遵守以下所有要求，违反任何一条都将导致输出无效：
1. **只返回纯JSON格式结果，绝对不要添加任何解释、说明、Markdown、代码块或额外文字**
2. 推荐3款当前市场上真实存在的新能源汽车
3. 每款车的信息必须准确，包括品牌、型号、价格、续航、动力类型、车型、座位数、加速时间、主要配置和推荐理由
4. image字段只能使用以下两个值之一：brand_car1, brand_car3
5. 所有字段必须与示例格式完全一致，不能新增或缺失字段

返回格式示例：
{

"recommendations": [
{
"brand": "比亚迪",

"model": "汉EV",

"price": "25.98万",

"range": "605公里",

"powerType": "纯电动",

"bodyType": "轿车",

"seatCount": "5座",

"acceleration": "3.9秒",

"keyFeatures": ["自动驾驶", "全景天窗", "座椅加热", "DiLink系统"],

"matchReason": "比亚迪旗舰电动轿车，搭载刀片电池技术，安全性高",

"image": "brand_car1"
}
]
}`;


4. features/service/src/main/ets/service/AICarRecommendService.ts

    问题：AI 返回的 JSON 格式需要转换为应用内部统一的RecommendResult格式

    解决方案：实现格式转换方法，添加输出验证机制，确保数据符合应用要求

    typescript
   运行
   /**
* 转换AI响应为推荐结果格式
  */

  private convertAIResponseToResults(aiRecommendations: AICarRecommendation[]): RecommendResult[] {

  return aiRecommendations.map((car, index) => {

  const result: RecommendResult = {

  car,

  score: 100 - index * 5, // 按推荐顺序给分

  reasons: [car.matchReason]
  };

  return result;
  });
  }

// 输出验证

const content = aiResponse.choices[0].message.content;

const parsedResult = JSON.parse(content) as AIResponseContent;

if (!parsedResult.recommendations || !Array.isArray(parsedResult.recommendations)) {

throw new Error('API返回格式不正确');
}
