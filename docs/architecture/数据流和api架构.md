# 数据流和API架构

## API路由设计

```typescript
interface APIRoutes {
  // 项目生成相关
  'POST /api/projects/create': {
    body: SurveyData
    response: { projectId: string, status: 'generating' }
  }
  
  'GET /api/projects/:id': {
    response: PBLProject | { status: 'generating', progress: number }
  }
  
  // 对话交互相关  
  'POST /api/chat': {
    body: { projectId: string, message: string, stage?: PBLStage }
    response: { reply: string, suggestions?: string[], updatedContent?: any }
  }
  
  // 内容优化相关
  'POST /api/projects/:id/refine': {
    body: { section: string, feedback: string }
    response: { updatedSection: any }
  }
  
  // 文档导出相关
  'POST /api/export/pdf': {
    body: { projectId: string, format: 'teacher' | 'student' }
    response: { downloadUrl: string }
  }
  
  'POST /api/export/word': {
    body: { projectId: string }  
    response: { downloadUrl: string }
  }
}
```

## 数据流管理

```typescript
// 数据流设计
class DataFlowManager {
  // 四阶段内容生成流程
  async processProjectGeneration(surveyData: SurveyData): Promise<string> {
    const projectId = generateId()
    
    // 启动异步生成流程
    this.startGenerationProcess(projectId, surveyData)
    
    return projectId
  }
  
  private async startGenerationProcess(projectId: string, survey: SurveyData) {
    try {
      // 阶段1: 项目分析与框架设计
      await this.updateProgress(projectId, 10, "分析需求调研表...")
      const framework = await this.aiService.analyzeAndCreateFramework(survey)
      
      // 阶段2: 生成五个PBL阶段设计
      await this.updateProgress(projectId, 40, "设计项目阶段...")
      const stages = await this.aiService.generateStages(framework)
      
      // 阶段3: 生成工具模板和评价体系
      await this.updateProgress(projectId, 70, "生成教学工具...")
      const templates = await this.aiService.generateTemplates(stages)
      
      // 阶段4: 生成教学资源和完整文档
      await this.updateProgress(projectId, 90, "整合教学资源...")
      const resources = await this.aiService.generateResources(framework)
      
      // 保存完整项目
      const project: PBLProject = { framework, stages, templates, resources }
      await this.saveProject(projectId, project)
      
      await this.updateProgress(projectId, 100, "生成完成")
      
    } catch (error) {
      await this.updateProgress(projectId, -1, `生成失败: ${error.message}`)
    }
  }
}
```

## AI服务集成架构

```typescript
// AI 服务抽象层
interface AIService {
  generateContent(prompt: string, context: ProjectContext): Promise<string>
  refineContent(content: string, feedback: string): Promise<string>
  analyzeRequirements(survey: SurveyData): Promise<RequirementsAnalysis>
}

// OpenAI 服务实现
class OpenAIService implements AIService {
  private client: OpenAI
  
  constructor() {
    this.client = new OpenAI({
      apiKey: process.env.OPENAI_API_KEY
    })
  }
  
  async generateContent(prompt: string, context: ProjectContext): Promise<string> {
    const response = await this.client.chat.completions.create({
      model: "gpt-4",
      messages: [
        { role: "system", content: this.buildSystemPrompt(context) },
        { role: "user", content: prompt }
      ],
      temperature: 0.7,
      max_tokens: 2000
    })
    
    return response.choices[0].message.content || ""
  }
  
  private buildSystemPrompt(context: ProjectContext): string {
    return `你是一位专业的PBL教学设计专家，专门为${context.gradeLevel}年级设计跨学科项目化学习方案。
    
请基于以下要求生成内容：
- 年级水平: ${context.gradeLevel}
- 学科融合: ${context.subjects.join(", ")}
- 课时安排: ${context.duration}
- 班级规模: ${context.classSize}

确保生成的内容：
1. 符合该年级学生的认知水平
2. 具备清晰的学习目标和评价标准
3. 包含具体可操作的活动设计
4. 提供必要的工具模板和资源支持`
  }
}

// Claude 服务实现（备用）
class ClaudeService implements AIService {
  private client: Anthropic
  
  constructor() {
    this.client = new Anthropic({
      apiKey: process.env.CLAUDE_API_KEY
    })
  }
  
  async generateContent(prompt: string, context: ProjectContext): Promise<string> {
    const message = await this.client.messages.create({
      model: "claude-3-5-sonnet-20241022",
      max_tokens: 2000,
      system: this.buildSystemPrompt(context),
      messages: [{ role: "user", content: prompt }]
    })
    
    return message.content[0].type === 'text' ? message.content[0].text : ""
  }
}
```

---
