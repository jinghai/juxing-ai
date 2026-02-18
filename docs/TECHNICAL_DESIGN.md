# 剧星AI - 技术设计文档

> 版本: V1.0  
> 日期: 2026-02-19  
> 状态: MVP开发版

## 一、系统架构

### 1.1 整体架构图

```
┌─────────────────────────────────────────────────────────────────┐
│                        客户端 (Next.js)                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   Web 端    │  │   H5 端    │  │  微信小程序  │             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
└─────────┼────────────────┼────────────────┼─────────────────────┘
          │                │                │
          └────────────────┼────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Next.js API Routes                          │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  /api/auth  │  │ /api/ai    │  │/api/content│             │
│  └──────┬──────┘  └──────┬──────┘  └──────┬──────┘             │
└─────────┼────────────────┼────────────────┼─────────────────────┘
          │                │                │
          └────────────────┼────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Supabase (自建)                             │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │   Auth      │  │  Database   │  │   Storage   │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
└─────────────────────────────────────────────────────────────────┘
          │                │                │
          └────────────────┼────────────────┘
                           ▼
┌─────────────────────────────────────────────────────────────────┐
│                     AI Providers (硅基流动)                    │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐             │
│  │  文本生成   │  │  图片生成   │  │  视频生成   │             │
│  │  (LLM)      │  │  (SD)       │  │  (Video)    │             │
│  └─────────────┘  └─────────────┘  └─────────────┘             │
│  ┌─────────────┐  ┌─────────────┐                               │
│  │  语音合成   │  │  语音识别   │                               │
│  │  (TTS)      │  │  (ASR)      │                               │
│  └─────────────┘  └─────────────┘                               │
└─────────────────────────────────────────────────────────────────┘
```

### 1.2 技术栈

| 层级 | 技术选型 | 说明 |
|------|----------|------|
| 前端框架 | Next.js 14 (App Router) | 响应式设计，自适应 web/h5 |
| UI 组件 | Tailwind CSS + shadcn/ui | 现代简洁设计 |
| 状态管理 | Zustand | 轻量级状态管理 |
| 后端 | Next.js API Routes | 服务端API |
| 数据库 | Supabase PostgreSQL | 自建 Supabase |
| 认证 | Supabase Auth | 手机号短信验证 |
| 存储 | Supabase Storage | 图片/视频存储 |
| AI API | 硅基流动 (SiliconFlow) | 免费模型优先 |
| 部署 | Vercel (前端) + 自建服务器 (Supabase) | MVP阶段 |

## 二、数据库设计

### 2.1 表结构

```sql
-- 用户表
CREATE TABLE profiles (
  id UUID PRIMARY KEY REFERENCES auth.users(id) ON DELETE CASCADE,
  phone VARCHAR(20) UNIQUE NOT NULL,
  nickname VARCHAR(50),
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 额度表
CREATE TABLE user_quotas (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  quota_type VARCHAR(20) NOT NULL, -- 'script_tokens', 'images', 'video_minutes', 'audio_hours'
  amount BIGINT NOT NULL DEFAULT 0,
  used_amount BIGINT NOT NULL DEFAULT 0,
  expire_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW(),
  UNIQUE(user_id, quota_type)
);

-- 邀请记录表
CREATE TABLE invitations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  inviter_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  invitee_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  quota_reward JSONB DEFAULT '{"video_minutes": 30, "images": 50}',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 剧本表
CREATE TABLE scripts (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  title VARCHAR(200) NOT NULL,
  description TEXT,
  genre VARCHAR(50), -- '言情', '悬疑', '搞笑'
  episodes INT DEFAULT 1,
  content JSONB NOT NULL,
  status VARCHAR(20) DEFAULT 'draft', -- 'draft', 'generating', 'completed', 'failed'
  created_at TIMESTAMPTZ DEFAULT NOW(),
  updated_at TIMESTAMPTZ DEFAULT NOW()
);

-- 角色表
CREATE TABLE characters (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  script_id UUID REFERENCES scripts(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL,
  gender VARCHAR(10),
  age_range VARCHAR(20),
  style VARCHAR(50),
  image_url TEXT,
  description JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 场景表
CREATE TABLE scenes (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  script_id UUID REFERENCES scripts(id) ON DELETE CASCADE,
  name VARCHAR(100) NOT NULL,
  scene_type VARCHAR(50), -- '家庭', '职场', '户外', '古风'
  image_url TEXT,
  description JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 分镜表
CREATE TABLE storyboards (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  script_id UUID REFERENCES scripts(id) ON DELETE CASCADE,
  episode_num INT NOT NULL,
  scene_order INT NOT NULL,
  shot_type VARCHAR(20), -- '推镜', '拉镜', '固定'
  description TEXT,
  dialogue TEXT,
  image_url TEXT,
  video_url TEXT,
  duration INT, -- 秒
  status VARCHAR(20) DEFAULT 'pending',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 成品视频表
CREATE TABLE videos (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  script_id UUID REFERENCES scripts(id) ON DELETE CASCADE,
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  title VARCHAR(200),
  video_url TEXT NOT NULL,
  thumbnail_url TEXT,
  duration INT,
  resolution VARCHAR(20) DEFAULT '720p',
  status VARCHAR(20) DEFAULT 'processing',
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 内容审核记录表
CREATE TABLE content_reviews (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  content_type VARCHAR(20) NOT NULL, -- 'script', 'image', 'video'
  content_id UUID NOT NULL,
  content_text TEXT,
  content_url TEXT,
  status VARCHAR(20) DEFAULT 'pending', -- 'pending', 'approved', 'rejected'
  reject_reason TEXT,
  reviewed_at TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- 违规记录表
CREATE TABLE violations (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID REFERENCES profiles(id) ON DELETE CASCADE,
  content_review_id UUID REFERENCES content_reviews(id) ON DELETE SET NULL,
  violation_type VARCHAR(50),
  description TEXT,
  ban_until TIMESTAMPTZ,
  created_at TIMESTAMPTZ DEFAULT NOW()
);
```

### 2.2 RLS 策略

```sql
-- 启用 RLS
ALTER TABLE profiles ENABLE ROW LEVEL SECURITY;
ALTER TABLE user_quotas ENABLE ROW LEVEL SECURITY;
ALTER TABLE scripts ENABLE ROW LEVEL SECURITY;
ALTER TABLE characters ENABLE ROW LEVEL SECURITY;
ALTER TABLE scenes ENABLE ROW LEVEL SECURITY;
ALTER TABLE storyboards ENABLE ROW LEVEL SECURITY;
ALTER TABLE videos ENABLE ROW LEVEL SECURITY;
ALTER TABLE content_reviews ENABLE ROW LEVEL SECURITY;
ALTER TABLE violations ENABLE ROW LEVEL SECURITY;

-- 用户只能查看自己的数据
CREATE POLICY "用户查看自己数据" ON profiles
  FOR SELECT USING (auth.uid() = id);

CREATE POLICY "用户管理自己额度" ON user_quotas
  FOR ALL USING (auth.uid() = user_id);

CREATE POLICY "用户管理自己剧本" ON scripts
  FOR ALL USING (auth.uid() = user_id);

CREATE POLICY "用户管理自己角色" ON characters
  FOR ALL USING (auth.uid() IN (SELECT user_id FROM scripts WHERE id = script_id));
```

## 三、API 接口设计

### 3.1 认证接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/auth/send-code | 发送短信验证码 |
| POST | /api/auth/verify-code | 验证验证码并登录 |
| POST | /api/auth/logout | 退出登录 |
| GET | /api/auth/me | 获取当前用户信息 |

### 3.2 额度接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/quotas | 获取用户额度 |
| POST | /api/quotas/invite | 邀请好友获取额度 |

### 3.3 创作接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/scripts/generate | AI生成剧本 |
| GET/POST/PUT/DELETE | /api/scripts | 剧本CRUD |
| POST | /api/characters/generate | AI生成角色 |
| POST | /api/scenes/generate | AI生成场景 |
| POST | /api/storyboards/generate | AI生成分镜 |
| POST | /api/videos/generate | AI生成视频 |
| POST | /api/videos/export | 导出视频 |

### 3.4 内容审核接口

| 方法 | 路径 | 说明 |
|------|------|------|
| POST | /api/content/review | 提交内容审核 |
| GET | /api/content/reviews | 获取审核记录 |

### 3.5 用户接口

| 方法 | 路径 | 说明 |
|------|------|------|
| GET | /api/user/profile | 获取用户资料 |
| PUT | /api/user/profile | 更新用户资料 |
| GET | /api/user/creations | 获取用户创作列表 |

## 四、AI 服务集成

### 4.1 硅基流动 API 对接

```typescript
// AI Provider 配置
interface AIProvider {
  name: string;
  apiKey: string;
  baseUrl: string;
  models: {
    text: string;
    image: string;
    video: string;
    tts: string;
    asr: string;
  };
}

// 硅基流动配置
const siliconFlowConfig = {
  name: 'SiliconFlow',
  apiKey: process.env.SILICONFLOW_API_KEY,
  baseUrl: 'https://api.siliconflow.cn/v1',
  models: {
    text: 'Qwen/Qwen2.5-7B-Instruct',        // 文本生成
    image: 'stabilityai/stable-diffusion-3', // 图片生成
    video: 'Zhipu/Video-01',                  // 视频生成 (预留)
    tts: 'iFlytek/Sparks',                    // 语音合成
    asr: 'iFlytek/Sparks',                    // 语音识别
  }
};
```

### 4.2 预留厂商接口

```typescript
// 厂商枚举
enum AIProviderType {
  SILICONFLOW = 'siliconflow',
  BYTEDANCE = 'bytedance',   // 字节即梦
  KUAISHOU = 'kuaishou',     // 快手可灵
  TENCENT = 'tencent',       // 腾讯混元
  IFLYTEK = 'iflytek',       // 讯飞星火
}

// 厂商切换逻辑
async function generateWithFallback(
  providerType: AIProviderType,
  params: GenerateParams
): Promise<GenerateResult> {
  const providers = getProviderOrder(providerType); // 获取厂商优先级
  
  for (const provider of providers) {
    try {
      return await provider.generate(params);
    } catch (error) {
      console.warn(`${provider.name} failed, trying next...`);
      continue;
    }
  }
  
  throw new Error('All providers failed');
}
```

### 4.3 额度调度策略

```typescript
interface Quota调度策略 {
  // 1. 优先使用快过期的额度
  priority: 'expire' | 'monthly' | 'normal',
  // 2. 故障自动转移
  fallback: boolean,
  // 3. 额度不足提醒
  threshold: number, // 剩余20%时提醒
}

function getOptimalQuota(userId: string, quotaType: string): UserQuota {
  const quotas = getUserQuotas(userId, quotaType);
  
  // 优先快过期的
  const soonExpire = quotas
    .filter(q => q.expire_at && q.expire_at < Date.now() + 7 * 24 * 60 * 60 * 1000)
    .sort((a, b) => a.expire_at - b.expire_at);
  
  if (soonExpire.length > 0) return soonExpire[0];
  
  // 其次当月清零的
  const monthly = quotas.filter(q => q.reset_monthly);
  
  return quotas[0];
}
```

## 五、前端设计

### 5.1 页面结构

```
/                           # 首页（落地页）
/login                      # 登录页
/register                   # 注册页
/dashboard                  # 控制台（创作中心）
/create                     # 创建新短剧
  /create/idea              # 输入创意
  /create/script             # 剧本生成
  /create/characters        # 角色创建
  /create/scenes            # 场景创建
  /create/storyboard        # 分镜创建
  /create/video             # 视频生成
  /create/export            # 导出分发
/library                    # 作品库
/profile                    # 个人中心
  /profile/quota             # 额度管理
  /profile/invitations      # 邀请好友
  /profile/settings          # 设置
/help                       # 帮助中心
```

### 5.2 核心组件

| 组件 | 说明 |
|------|------|
| AuthForm | 登录/注册表单 |
| QuotaDisplay | 额度展示组件 |
| ScriptEditor | 剧本编辑器 |
| CharacterGenerator | 角色生成器 |
| SceneGenerator | 场景生成器 |
| StoryboardEditor | 分镜编辑器 |
| VideoPlayer | 视频播放器 |
| ExportModal | 导出弹窗 |
| ReviewAlert | 审核提示 |

### 5.3 响应式设计

```css
/* Tailwind 响应式断点 */
/* 移动端 < 640px */
--breakpoint-sm: 640px;
/* 平板 >= 640px */
--breakpoint-md: 768px;
/* 桌面 >= 1024px */
--breakpoint-lg: 1024px;
/* 大屏 >= 1280px */
--breakpoint-xl: 1280px;

/* 移动优先设计 */
.container {
  @apply mx-auto px-4;
}

.btn-primary {
  @apply bg-primary text-white px-6 py-3 rounded-lg;
  @apply hover:bg-primary-dark transition-colors;
  @apply md:px-8 md:py-4; /* 平板以上更大 */
}
```

## 六、安全设计

### 6.1 API 安全

```typescript
// Rate Limiting
const rateLimit = {
  windowMs: 15 * 60 * 1000, // 15分钟
  max: 100 // 最多100次请求
};

// API Key 加密存储
const encryptedKey = await encrypt(process.env.SILICONFLOW_API_KEY);

// 请求签名
function signRequest(params: object, timestamp: number): string {
  const payload = JSON.stringify(params) + timestamp;
  return crypto.createHmac('sha256', SECRET_KEY).update(payload).digest('hex');
}
```

### 6.2 内容审核

```typescript
// 敏感词列表（基础版）
const sensitiveWords = [
  // 政治敏感
  // 色情暴力
  // 违规宣传
  // ...
];

// 审核服务
async function reviewContent(content: string, type: string): Promise<ReviewResult> {
  // 1. 敏感词过滤
  const matchedWords = sensitiveWords.filter(word => 
    content.toLowerCase().includes(word.toLowerCase())
  );
  
  if (matchedWords.length > 0) {
    return { status: 'rejected', reason: `包含敏感词: ${matchedWords.join(', ')}` };
  }
  
  // 2. AI 审核（预留）
  // const aiResult = await aiReview(content);
  
  return { status: 'approved' };
}
```

## 七、性能优化

### 7.1 前端优化

- 路由预加载 (next/link prefetch)
- 图片懒加载 (next/image)
- 组件 Code Splitting
- 状态缓存 (Zustand persist)

### 7.2 后端优化

- API 响应缓存 (Next.js cache)
- 数据库查询优化 (索引)
- AI 请求超时处理
- 异步任务队列 (视频生成)

### 7.3 预估性能指标

| 指标 | 目标值 |
|------|--------|
| 首屏加载 | ≤3s |
| 剧本生成 | ≤10s |
| 图片生成 | ≤10s |
| 视频生成 | ≤60s |
| 配音生成 | ≤30s |
| 系统崩溃率 | ≤0.5% |
| API 成功率 | ≥95% |

## 八、部署架构

### 8.1 MVP 部署

```
┌─────────────────┐
│   CDN (Cloudflare) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│  Vercel (Next.js) │  ── 前端应用
└────────┬────────┘
         │
         │ API Calls
         ▼
┌─────────────────┐
│ Supabase (自建)  │  ── 数据库/认证/存储
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ 硅基流动 API      │  ── AI 服务
└─────────────────┘
```

### 8.2 环境变量

```env
# Supabase
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxx
SUPABASE_SERVICE_ROLE_KEY=xxx

# 硅基流动
SILICONFLOW_API_KEY=sk-xxx

# 其他厂商预留
BYTEDANCE_API_KEY=
KUAISHOU_API_KEY=
TENCENT_API_KEY=
IFLYTEK_API_KEY=

# 应用配置
NEXT_PUBLIC_APP_URL=http://localhost:3000
```
