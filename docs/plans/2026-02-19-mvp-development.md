# 剧星AI MVP 开发计划

> **For Claude:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task.

**Goal:** 15天内完成MVP开发、测试、上线，实现"创意→剧本→角色/场景→分镜→视频合成→配音字幕→导出分发"全链路闭环。

**Architecture:** Next.js 14 (App Router) + Supabase (自建) + 硅基流动API

**Tech Stack:** Next.js, TypeScript, Tailwind CSS, Supabase, Zustand

---

## 开发阶段总览

| 阶段 | 天数 | 核心任务 |
|------|------|----------|
| 阶段一 | Day 1 | 项目初始化 |
| 阶段二 | Day 2-3 | 认证模块 |
| 阶段三 | Day 4-5 | 额度模块 |
| 阶段四 | Day 6-8 | 创作模块（剧本/角色/场景/分镜） |
| 阶段五 | Day 9-11 | 视频合成模块 |
| 阶段六 | Day 12-13 | 配音字幕/分发导出 |
| 阶段七 | Day 14 | 个人中心/内容审核 |
| 阶段八 | Day 15 | 测试/优化/部署上线 |

---

## 阶段一：项目初始化 (Day 1)

### Task 1.1: 初始化 Next.js 项目

**Files:**
- Create: `/workspace/opencode/juxing-ai/package.json`
- Create: `/workspace/opencode/juxing-ai/next.config.js`
- Create: `/workspace/opencode/juxing-ai/tailwind.config.ts`
- Create: `/workspace/opencode/juxing-ai/tsconfig.json`

**Step 1: 创建项目结构**

```bash
npx create-next-app@latest juxing-ai --typescript --tailwind --eslint --app --src-dir --import-alias "@/*" --use-npm
```

**Step 2: 安装依赖**

```bash
npm install @supabase/supabase-js @supabase/ssr zustand lucide-react clsx tailwind-merge
npm install -D @types/node @types/react @types/react-dom
```

**Step 3: 配置环境变量**

创建 `.env.local`:

```env
NEXT_PUBLIC_SUPABASE_URL=https://xxx.supabase.co
NEXT_PUBLIC_SUPABASE_ANON_KEY=xxx
SUPABASE_SERVICE_ROLE_KEY=xxx
SILICONFLOW_API_KEY=sk-xxx
```

**Step 4: 提交**

```bash
git add .
git commit -m "feat: 初始化Next.js项目"
```

### Task 1.2: 配置 Supabase 客户端

**Files:**
- Create: `src/lib/supabase/client.ts`
- Create: `src/lib/supabase/server.ts`
- Create: `src/lib/supabase/admin.ts`

**Step 1: 创建 Supabase 客户端**

```typescript
// src/lib/supabase/client.ts
import { createBrowserClient } from '@supabase/ssr'

export function createClient() {
  return createBrowserClient(
    process.env.NEXT_PUBLIC_SUPABASE_URL!,
    process.env.NEXT_PUBLIC_SUPABASE_ANON_KEY!
  )
}
```

**Step 2: 运行测试验证**

```bash
npm run build
# 预期: 编译成功
```

---

## 阶段二：认证模块 (Day 2-3)

### Task 2.1: 用户注册（手机号+短信验证码）

**Files:**
- Create: `src/app/api/auth/send-code/route.ts`
- Create: `src/app/api/auth/verify-code/route.ts`
- Create: `src/components/auth/AuthForm.tsx`
- Test: `src/app/api/auth/send-code.test.ts`

**Step 1: 编写测试**

```typescript
// 测试: 发送验证码接口
test('POST /api/auth/send-code 返回成功', async () => {
  const res = await POST('/api/auth/send-code', {
    phone: '13800138000'
  })
  expect(res.status).toBe(200)
  expect(res.json()).toHaveProperty('success', true)
})
```

**Step 2: 实现发送验证码**

```typescript
// src/app/api/auth/send-code/route.ts
import { NextResponse } from 'next/server'
import { createClient } from '@/lib/supabase/admin'

export async function POST(request: Request) {
  const { phone } = await request.json()
  
  // 生成6位验证码
  const code = Math.floor(100000 + Math.random() * 900000).toString()
  
  // 存储验证码（5分钟有效）
  // TODO: 对接短信发送服务
  
  return NextResponse.json({ success: true, code })
}
```

### Task 2.2: 用户登录

**Files:**
- Modify: `src/app/api/auth/verify-code/route.ts`
- Create: `src/app/api/auth/logout/route.ts`
- Create: `src/app/api/auth/me/route.ts`

**Step 1: 编写测试**

```typescript
test('验证码登录成功', async () => {
  const res = await POST('/api/auth/verify-code', {
    phone: '13800138000',
    code: '123456'
  })
  expect(res.status).toBe(200)
  expect(res.json()).toHaveProperty('session')
})
```

### Task 2.3: 登录页面

**Files:**
- Create: `src/app/login/page.tsx`
- Create: `src/app/register/page.tsx`
- Create: `src/components/auth/LoginForm.tsx`

---

## 阶段三：额度模块 (Day 4-5)

### Task 3.1: 额度数据表初始化

**Files:**
- Create: `src/lib/db/quotas.ts`
- Create: `src/app/api/quotas/route.ts`

**Step 1: 创建额度类型**

```typescript
type QuotaType = 'script_tokens' | 'images' | 'video_minutes' | 'audio_hours'

interface UserQuota {
  user_id: string
  quota_type: QuotaType
  amount: number
  used_amount: number
  expire_at: Date | null
}
```

### Task 3.2: 新用户额度发放

**Files:**
- Create: `src/lib/db/init-quota.ts`

**Step 1: 编写测试**

```typescript
test('新用户获得初始额度', async () => {
  const quotas = await initNewUserQuota('user-123')
  expect(quotas).toHaveLength(4)
  expect(quotas.find(q => q.quota_type === 'script_tokens')?.amount).toBe(1000000)
})
```

**Step 2: 实现额度发放**

```typescript
// 初始额度配置
const INITIAL_QUOTAS = {
  script_tokens: { amount: 1000000, expireDays: 7 },
  images: { amount: 50, expireDays: 7 },
  video_minutes: { amount: 10, expireDays: 7 },
  audio_hours: { amount: 2, expireDays: 7 }
}
```

### Task 3.3: 邀请好友机制

**Files:**
- Create: `src/app/api/quotas/invite/route.ts`
- Create: `src/components/quota/InviteModal.tsx`

---

## 阶段四：创作模块 (Day 6-8)

### Task 4.1: 剧本生成

**Files:**
- Create: `src/app/api/scripts/generate/route.ts`
- Create: `src/lib/ai/script-generator.ts`
- Create: `src/components/editor/ScriptEditor.tsx`

**Step 1: 编写测试**

```typescript
test('AI生成剧本返回有效内容', async () => {
  const result = await generateScript({
    idea: '一个程序员穿越到古代',
    genre: '言情',
    episodes: 3
  })
  expect(result).toHaveProperty('title')
  expect(result).toHaveProperty('episodes')
  expect(result.episodes).toHaveLength(3)
})
```

**Step 2: 实现剧本生成**

```typescript
// 使用硅基流动API生成剧本
async function generateScript(params: GenerateScriptParams) {
  const prompt = buildScriptPrompt(params)
  const response = await siliconFlow.chat.completions.create({
    model: 'Qwen/Qwen2.5-7B-Instruct',
    messages: [{ role: 'user', content: prompt }]
  })
  return parseScriptResponse(response.choices[0].message.content)
}
```

### Task 4.2: 角色生成

**Files:**
- Create: `src/app/api/characters/generate/route.ts`
- Create: `src/lib/ai/character-generator.ts`
- Create: `src/components/editor/CharacterEditor.tsx`

### Task 4.3: 场景生成

**Files:**
- Create: `src/app/api/scenes/generate/route.ts`
- Create: `src/lib/ai/scene-generator.ts`
- Create: `src/components/editor/SceneEditor.tsx`

### Task 4.4: 分镜拆解

**Files:**
- Create: `src/app/api/storyboards/generate/route.ts`
- Create: `src/lib/ai/storyboard-generator.ts`
- Create: `src/components/editor/StoryboardEditor.tsx`

---

## 阶段五：视频合成模块 (Day 9-11)

### Task 5.1: 视频生成

**Files:**
- Create: `src/app/api/videos/generate/route.ts`
- Create: `src/lib/ai/video-generator.ts`

**Step 1: 编写测试**

```typescript
test('视频生成请求创建成功', async () => {
  const job = await createVideoJob({
    storyboardIds: ['id1', 'id2'],
    quality: '720p'
  })
  expect(job).toHaveProperty('id')
  expect(job.status).toBe('pending')
})
```

### Task 5.2: 视频合成

**Files:**
- Create: `src/lib/video/composer.ts`
- Create: `src/components/player/VideoPlayer.tsx`

---

## 阶段六：配音字幕/分发导出 (Day 12-13)

### Task 6.1: 配音生成

**Files:**
- Create: `src/app/api/audio/generate/route.ts`
- Create: `src/lib/ai/tts-generator.ts`

### Task 6.2: 字幕生成

**Files:**
- Create: `src/lib/video/subtitle-generator.ts`

### Task 6.3: 视频导出

**Files:**
- Create: `src/app/api/videos/export/route.ts`
- Create: `src/components/export/ExportModal.tsx`

---

## 阶段七：个人中心/内容审核 (Day 14)

### Task 7.1: 个人中心

**Files:**
- Create: `src/app/profile/page.tsx`
- Create: `src/components/profile/ProfileCard.tsx`
- Create: `src/components/profile/QuotaDisplay.tsx`
- Create: `src/app/profile/quotas/page.tsx`
- Create: `src/app/profile/invitations/page.tsx`

### Task 7.2: 内容审核

**Files:**
- Create: `src/app/api/content/review/route.ts`
- Create: `src/lib/moderation/content-moderator.ts`

---

## 阶段八：测试/优化/部署上线 (Day 15)

### Task 8.1: 全流程测试

**Files:**
- Test: `tests/e2e/full-workflow.test.ts`

### Task 8.2: 性能优化

- 图片懒加载
- API 缓存
- 数据库索引优化

### Task 8.3: 部署上线

**Files:**
- Create: `vercel.json`
- Create: `Dockerfile`

---

## 提交规范

每个任务完成后提交:

```bash
git add .
git commit -m "feat: [任务描述]"
```

**提交信息格式:**
- `feat:` 新功能
- `fix:` 修复
- `refactor:` 重构
- `test:` 测试
- `docs:` 文档
- `chore:` 杂项

---

## 验收标准

每个阶段完成需满足:
1. 代码提交完成
2. 对应测试通过
3. 页面可访问/功能可用
