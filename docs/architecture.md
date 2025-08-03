# PBL课案Agent平台 - 后端架构文档

## 项目概述

### 简介

该文档概述了 PBL课案Agent平台 的整体项目架构，包括后端系统、共享服务和非 UI 特定关注点。其主要目标是作为 AI 驱动开发的指导性架构蓝图，确保一致性和对选定模式和技术的遵守。

**与前端架构的关系：**
本项目采用 Next.js 全栈应用架构，前后端紧密集成。本文档中记录的核心技术栈选择对整个项目是决定性的，包括前端组件。

### 技术栈选择分析

基于项目需求分析：
- **技术栈明确指定**：Next.js + TypeScript + OpenAI/Claude API
- **架构模式**：全栈单体应用架构
- **部署策略**：Vercel 云平台部署

**选择 Next.js 的核心优势：**

1. **AI 集成优势**: Next.js API routes 非常适合处理 OpenAI/Claude API 调用
2. **简化部署**: Vercel 部署支持减少运维复杂度  
3. **TypeScript 支持**: 强类型约束提高代码质量
4. **性能优化**: 内置的性能优化适合内容生成场景

**启动模板建议：**
从标准 Next.js TypeScript 项目开始构建，无额外启动模板依赖，确保架构清晰可控。

---

## 高级架构设计

### 系统概览图

```
┌─────────────────────────────────────────────────────────────┐
│                    PBL课案Agent平台                          │
├─────────────────────────────────────────────────────────────┤
│  Frontend (Next.js Pages/Components)                       │
│  ├── 对话界面 (Chat Interface)                              │
│  ├── 设计流程界面 (4-Stage Design Flow)                     │
│  ├── 预览与导出 (Preview & Export)                          │
│  └── 项目管理 (Project Management)                          │
├─────────────────────────────────────────────────────────────┤
│  API Layer (Next.js API Routes)                            │
│  ├── /api/chat - AI 对话处理                               │
│  ├── /api/generate - 内容生成                              │
│  ├── /api/export - PDF/Word 导出                           │
│  └── /api/projects - 项目管理                              │
├─────────────────────────────────────────────────────────────┤
│  Core Services                                             │
│  ├── AI Service (OpenAI/Claude)                            │
│  ├── Content Generation Engine                             │
│  ├── Template Management                                   │
│  └── Export Service                                        │
├─────────────────────────────────────────────────────────────┤
│  Data Layer                                                │
│  ├── Session Storage (对话状态)                            │
│  ├── Project Storage (课案数据)                            │
│  ├── Template Storage (模板库)                             │
│  └── User Preferences                                      │
└─────────────────────────────────────────────────────────────┘
```

### 核心架构决策

**1. 单体全栈应用**
- **选择理由**: 简化部署，加速开发，减少运维复杂度
- **适用场景**: 教育工具，用户规模可控，功能相对集中

**2. 分层架构模式**
- **表现层**: Next.js React 组件
- **API 层**: Next.js API Routes
- **业务逻辑层**: 服务类和工具函数
- **数据层**: 本地存储 + 外部 API

**3. 事件驱动的内容生成**
```typescript
// 设计流程状态机
type DesignStage = 'problem' | 'solution' | 'implementation' | 'assessment'
type StageStatus = 'pending' | 'in_progress' | 'completed' | 'reviewing'

interface DesignFlow {
  currentStage: DesignStage
  stages: Record<DesignStage, StageContent>
  context: ProjectContext
}
```

### 关键架构模式

**1. 生成器模式 (Generator Pattern)**
```typescript
interface ContentGenerator {
  generateStage(stage: DesignStage, context: ProjectContext): Promise<StageContent>
  refineContent(content: StageContent, feedback: string): Promise<StageContent>
}
```

**2. 策略模式 (Strategy Pattern)**  
- 不同 AI 模型的适配 (OpenAI vs Claude)
- 多种导出格式 (PDF vs Word)
- 可扩展的模板系统

**3. 观察者模式 (Observer Pattern)**
- 设计流程状态变更通知
- 内容生成进度追踪

### 数据流架构

```
用户输入 → Chat Interface → API Route → AI Service → Content Generator 
    ↓
Template Engine → Validation → State Update → UI Refresh → Export Ready
```

---

## 系统组件和服务

### 核心服务组件架构

```typescript
// 核心服务架构
interface PBLPlatformServices {
  // 1. 内容生成引擎
  contentGenerationService: {
    projectDesigner: ProjectDesignEngine      // 项目主题设计
    stageDesigner: StageDesignEngine          // 各阶段活动设计  
    templateGenerator: TemplateGenerator      // 工具模板生成
    resourceGenerator: ResourceGenerator      // 教学资源生成
  }
  
  // 2. AI 对话服务
  conversationService: {
    chatEngine: ChatEngine                    // 对话处理
    contextManager: ContextManager            // 上下文管理
    feedbackProcessor: FeedbackProcessor     // 反馈处理
  }
  
  // 3. 文档生成服务
  documentService: {
    pdfGenerator: PDFGenerator               // PDF 生成
    wordGenerator: WordGenerator             // Word 生成
    templateEngine: TemplateEngine           // 模板引擎
  }
  
  // 4. 项目管理服务
  projectService: {
    sessionManager: SessionManager          // 会话管理
    progressTracker: ProgressTracker        // 进度追踪
    versionControl: VersionControl          // 版本控制
  }
}
```

### 内容生成引擎详细设计

```typescript
// 项目设计引擎
class ProjectDesignEngine {
  async generateProject(requirements: SurveyData): Promise<PBLProject> {
    // 1. 分析需求调研表
    const analysis = await this.analyzeSurvey(requirements)
    
    // 2. 生成项目框架
    const framework = await this.generateFramework(analysis)
    
    // 3. 设计五个阶段的详细活动
    const stages = await this.generateStages(framework)
    
    // 4. 生成配套工具和模板
    const templates = await this.generateTemplates(stages)
    
    return {
      metadata: framework.metadata,
      stages: stages,
      templates: templates,
      resources: await this.generateResources(framework)
    }
  }
  
  private async generateFramework(analysis: SurveyAnalysis) {
    return {
      theme: "基于文学作品的跨学科探究",
      targetAudience: analysis.gradeLevel,
      duration: analysis.timeFrame,
      coreQuestion: "如何通过设计解决方案帮助古代人物完成任务？",
      learningObjectives: this.extractObjectives(analysis)
    }
  }
}

// 阶段设计引擎
class StageDesignEngine {
  async generateStage(
    stageType: PBLStage, 
    context: ProjectContext
  ): Promise<StageDesign> {
    const stageTemplates = {
      'startup': this.generateStartupStage,
      'exploration': this.generateExplorationStage,
      'design': this.generateDesignStage,
      'implementation': this.generateImplementationStage,
      'presentation': this.generatePresentationStage
    }
    
    return await stageTemplates[stageType](context)
  }
  
  private generateStartupStage(context: ProjectContext) {
    return {
      objectives: ["引入情境", "激发好奇心", "明确核心问题"],
      drivingQuestions: [
        "荔枝小姐为什么要长途跋涉去往长安？",
        "从岭南到长安路途遥远，我们要解决什么难题？"
      ],
      activities: [
        {
          name: "荔枝小姐见面会",
          type: "情境引入",
          duration: "1课时",
          tools: ["身份说明书模板", "KWL表格", "九宫格"]
        }
      ],
      deliverables: ["荔枝小姐身份说明书", "护送难题猜想九宫格", "KWL问题列表"]
    }
  }
}
```

### 文档生成服务架构

```typescript
// PDF 生成器 - 专门生成专业的PBL课案文档
class PDFGenerator {
  async generatePBLDocument(project: PBLProject): Promise<Buffer> {
    const doc = new PDFDocument({
      size: 'A4',
      margin: 40,
      font: 'fonts/SimSun.ttf' // 支持中文字体
    })
    
    // 1. 生成封面和基本信息
    this.addCoverPage(doc, project.metadata)
    
    // 2. 生成需求调研表（第1-2页）
    this.addSurveySection(doc, project.survey)
    
    // 3. 生成项目概述（第3页）
    this.addProjectOverview(doc, project.overview)
    
    // 4. 生成详细设计（第4-8页）
    this.addStagesDesign(doc, project.stages)
    
    // 5. 生成工具模板（第9-16页）
    this.addTemplateSection(doc, project.templates)
    
    // 6. 生成教学资源（第17-18页）
    this.addResourceSection(doc, project.resources)
    
    // 7. 生成AI工作流程（第19页）
    this.addAIWorkflow(doc, project.aiWorkflow)
    
    return doc.outputBuffer
  }
  
  private addStagesDesign(doc: PDFDocument, stages: PBLStage[]) {
    stages.forEach(stage => {
      // 生成阶段标题和目标
      doc.addPage()
        .fontSize(16)
        .text(`${stage.order}，${stage.title}：（${stage.duration}）`)
      
      // 生成驱动问题
      doc.fontSize(12)
        .text("驱动问题：")
      stage.drivingQuestions.forEach((q, i) => {
        doc.text(`${i+1}）${q}`)
      })
      
      // 生成活动设计表格
      this.addActivityTable(doc, stage.activities)
      
      // 生成工具对照表
      this.addToolMatrix(doc, stage.tools)
    })
  }
}
```

---

## 数据流和API架构

### API路由设计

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

### 数据流管理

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

### AI服务集成架构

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

## 技术栈详细说明

### 完整技术栈定义

```typescript
interface TechStack {
  // 前端技术栈
  frontend: {
    framework: 'Next.js 14'           // React 全栈框架
    language: 'TypeScript'            // 类型安全
    styling: 'Tailwind CSS'           // 样式框架
    uiComponents: 'Headless UI'       // 无头组件库
    stateManagement: 'Zustand'        // 轻量级状态管理
    formHandling: 'React Hook Form'   // 表单处理
  }
  
  // 后端技术栈
  backend: {
    runtime: 'Node.js'                // 运行时
    framework: 'Next.js API Routes'   // API 框架
    aiIntegration: 'Vercel AI SDK'    // AI 集成
    fileProcessing: 'PDFKit'          // PDF 生成
    docGeneration: 'Docxtemplater'    // Word 文档生成
  }
  
  // 数据存储
  storage: {
    database: 'Vercel PostgreSQL'     // 主数据库
    sessionStore: 'Vercel KV'         // 会话存储
    fileStorage: 'Vercel Blob'        // 文件存储
    caching: 'Vercel Edge Cache'      // 边缘缓存
  }
  
  // AI 服务
  aiServices: {
    primary: 'OpenAI GPT-4'           // 主要AI模型
    fallback: 'Claude 3.5 Sonnet'     // 备用AI模型
    embeddings: 'OpenAI text-embedding-3-small' // 向量化
  }
  
  // 部署和运维
  deployment: {
    platform: 'Vercel'               // 部署平台
    monitoring: 'Vercel Analytics'   // 监控分析
    logging: 'Vercel Functions Logs' // 日志系统
  }
}
```

### 数据模型设计

```typescript
// 核心数据模型
interface SurveyData {
  // 基础信息
  gradeLevel: '1-2' | '3-4' | '5-6' | '7-9' | '10-12'
  mainSubject: string
  fusionSubjects: string[]
  classSize: number
  duration: '6-8' | '10-12' | '15-20' | string
  schedule: 'intensive' | 'distributed' | 'mixed'
  
  // 主题方向
  hasProjectIdea: boolean
  projectTheme?: string
  themeType: 'culture' | 'tech' | 'social' | 'art' | 'environment' | 'other'
  specificPreference?: string
  educationGoals: string
  
  // 教学条件
  classroomType: string[]
  techEquipment: string[]
  materialBudget?: number
  parentSupport: 'high' | 'medium' | 'low' | 'none'
  communityResources: string[]
  schoolSupport: 'high' | 'medium' | 'low' | 'conservative'
  
  // 教师能力
  pblExperience: 'expert' | 'some' | 'beginner' | 'none'
  interdisciplinaryExperience: 'frequent' | 'occasional' | 'rare' | 'never'
  projectManagementSkill: 'strong' | 'good' | 'average' | 'need_support'
  mainConcerns: string[]
  
  // 学生情况
  academicLevel: 'excellent' | 'good' | 'average' | 'need_support'
  collaborationSkill: 'strong' | 'good' | 'average' | 'need_development'
  creativityLevel: 'active' | 'medium' | 'low' | 'need_stimulation'
  attentionSpan: number // 分钟
  interests: string[]
  
  // 课程要求
  curriculumStandards: string[]
  coreCompetencies: string[]
  hasExamPressure: boolean
  examPressureLevel?: 'high' | 'medium' | 'low'
  
  // 评价期望
  presentationPreference: string[]
  evaluationStyle: 'process' | 'result' | 'both'
  parentParticipation: 'deep' | 'moderate' | 'informed' | 'none'
  
  // 约束条件
  timeConstraints: {
    implementationPeriod: 'beginning' | 'middle' | 'end' | 'holiday'
    weeklyHours: number
    completionDeadline?: string
  }
  budgetLimit: number
  safetyRequirements: 'high' | 'normal'
  otherConstraints?: string
  
  // 个性化需求
  specialNeedsStudents: boolean
  teachingBreakthrough: string
  innovationGoals: string
  successCriteria: string
  personalDevelopmentGoals: string
  
  // 协作偏好
  designDepth: 'detailed' | 'framework' | 'key_points'
  needImplementationAdvice: boolean
  additionalRequirements?: string
}

interface PBLProject {
  id: string
  metadata: ProjectMetadata
  survey: SurveyData
  overview: ProjectOverview
  stages: PBLStage[]
  templates: TemplateCollection
  resources: ResourceCollection
  aiWorkflow: AIWorkflowDiagram
  createdAt: Date
  updatedAt: Date
}

interface PBLStage {
  order: number
  title: string
  duration: string
  objectives: string[]
  drivingQuestions: string[]
  activities: Activity[]
  tools: Tool[]
  deliverables: string[]
  evaluation: EvaluationCriteria
}
```

### 性能优化策略

```typescript
// 缓存策略
class CacheManager {
  // AI响应缓存
  private aiResponseCache = new Map<string, CachedResponse>()
  
  async getCachedAIResponse(prompt: string, context: ProjectContext): Promise<string | null> {
    const cacheKey = this.generateCacheKey(prompt, context)
    const cached = this.aiResponseCache.get(cacheKey)
    
    if (cached && !this.isExpired(cached)) {
      return cached.content
    }
    
    return null
  }
  
  async setCachedAIResponse(prompt: string, context: ProjectContext, content: string) {
    const cacheKey = this.generateCacheKey(prompt, context)
    this.aiResponseCache.set(cacheKey, {
      content,
      timestamp: Date.now(),
      ttl: 3600000 // 1小时
    })
  }
  
  // 模板预加载
  async preloadTemplates() {
    const commonTemplates = [
      'kwl-template',
      'activity-matrix',
      'evaluation-rubric',
      'project-overview'
    ]
    
    for (const templateId of commonTemplates) {
      await this.loadTemplate(templateId)
    }
  }
}

// 并发处理优化
class ConcurrentProcessor {
  async generateProjectConcurrently(survey: SurveyData): Promise<PBLProject> {
    // 并行生成各个部分
    const [framework, stages, templates, resources] = await Promise.all([
      this.generateFramework(survey),
      this.generateStages(survey),
      this.generateTemplates(survey),
      this.generateResources(survey)
    ])
    
    return {
      metadata: framework.metadata,
      overview: framework.overview,
      stages,
      templates,
      resources,
      survey,
      id: generateId(),
      createdAt: new Date(),
      updatedAt: new Date(),
      aiWorkflow: this.generateWorkflowDiagram()
    }
  }
}
```

---

## 安全性和可靠性

### 安全策略

```typescript
// API 安全中间件
export function withAuth(handler: NextApiHandler): NextApiHandler {
  return async (req, res) => {
    // 1. 验证API密钥或用户token
    const token = req.headers.authorization?.replace('Bearer ', '')
    if (!token || !isValidToken(token)) {
      return res.status(401).json({ error: 'Unauthorized' })
    }
    
    // 2. 速率限制
    const rateLimitResult = await checkRateLimit(req.ip)
    if (!rateLimitResult.success) {
      return res.status(429).json({ error: 'Too many requests' })
    }
    
    // 3. 输入验证
    const validationResult = validateInput(req.body)
    if (!validationResult.success) {
      return res.status(400).json({ error: 'Invalid input', details: validationResult.errors })
    }
    
    return handler(req, res)
  }
}

// 内容安全过滤
class ContentSafetyFilter {
  async filterContent(content: string): Promise<string> {
    // 1. 检查敏感内容
    const sensitiveCheck = await this.checkSensitiveContent(content)
    if (sensitiveCheck.containsSensitive) {
      throw new Error('Content contains sensitive information')
    }
    
    // 2. 数据脱敏
    const sanitized = this.sanitizePersonalInfo(content)
    
    // 3. 教育内容验证
    const educationCheck = await this.validateEducationalContent(sanitized)
    if (!educationCheck.isAppropriate) {
      throw new Error('Content not appropriate for educational use')
    }
    
    return sanitized
  }
}
```

### 错误处理和监控

```typescript
// 全局错误处理
class ErrorHandler {
  static handleAIServiceError(error: AIServiceError): ErrorResponse {
    // 记录错误
    logger.error('AI Service Error', {
      error: error.message,
      service: error.service,
      timestamp: new Date().toISOString(),
      stack: error.stack
    })
    
    // 返回用户友好的错误信息
    switch (error.type) {
      case 'RATE_LIMIT_EXCEEDED':
        return {
          message: '服务繁忙，请稍后重试',
          code: 'RATE_LIMIT',
          retryAfter: 60
        }
      
      case 'INVALID_API_KEY':
        return {
          message: '服务配置错误，请联系管理员',
          code: 'CONFIG_ERROR'
        }
      
      case 'CONTENT_FILTER':
        return {
          message: '内容不符合安全规范，请修改后重试',
          code: 'CONTENT_FILTER'
        }
      
      default:
        return {
          message: '生成过程中出现错误，请重试',
          code: 'GENERATION_ERROR'
        }
    }
  }
}

// 性能监控
class PerformanceMonitor {
  static async trackAPIPerformance<T>(
    operation: string,
    fn: () => Promise<T>
  ): Promise<T> {
    const startTime = Date.now()
    
    try {
      const result = await fn()
      const duration = Date.now() - startTime
      
      // 记录成功指标
      metrics.record('api.request.duration', duration, {
        operation,
        status: 'success'
      })
      
      return result
    } catch (error) {
      const duration = Date.now() - startTime
      
      // 记录失败指标
      metrics.record('api.request.duration', duration, {
        operation,
        status: 'error',
        error: error.constructor.name
      })
      
      throw error
    }
  }
}
```

---

## 总结

### 架构优势

1. **技术成熟度高**: 基于 Next.js 生态系统，技术栈稳定可靠
2. **开发效率优**: 全栈一体化开发，减少前后端协调成本
3. **部署运维简**: Vercel 平台提供一键部署和自动扩容
4. **AI 集成深**: 原生支持多种 AI 模型，确保服务稳定性
5. **扩展性强**: 模块化设计支持功能迭代和业务扩展

### 关键技术亮点

- **智能内容生成**: 基于教育专业知识的 AI 提示工程
- **文档标准化**: 专业的 PBL 课案文档生成能力
- **交互式优化**: 支持实时对话式内容调整
- **多格式导出**: PDF/Word 等多种格式文档输出
- **性能优化**: 缓存策略和并发处理提升用户体验

### 未来扩展方向

1. **多学科模板库**: 扩展支持更多学科的 PBL 模板
2. **协作功能**: 支持多教师协同设计课案
3. **学生端应用**: 开发学生学习过程追踪功能
4. **数据分析**: 提供教学效果分析和优化建议
5. **移动端适配**: 支持移动设备上的课案设计和查看

这个架构确保了 PBL课案Agent平台 能够生成高质量、标准化的教学设计文档，真正实现 AI 技术与教育实践的深度融合。