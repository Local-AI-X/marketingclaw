# 官网支付订阅系统设计文档

> 日期: 2026-06-16
> 状态: Draft

## 背景

MarketingClaw 完整版（Electron 客户端）已有完整的支付订阅系统（微信支付 + 支付宝），包含订阅档位（Lite/Pro/Max）、积分体系、充值包。但目前官网（ClawDesk）是纯展示型落地页，没有支付能力。

目标：在 ClawDesk 官网上新增支付宝网站商户支付入口，让用户可以直接在官网完成订阅购买流程，无需先下载客户端。

## 需求确认

| 决策项 | 选择 |
|--------|------|
| 支付能力 | 支付宝电脑网站支付（扫码模式） |
| 支付流程 | 用户在官网直接完成支付（不引导到客户端） |
| 登录要求 | 必须登录后才能支付 |
| 登录方式 | 手机号验证码登录（CloudBase SDK） |
| 订阅档位展示 | 沿用现有全部档位和充值包 |
| 后端架构 | 复用已有 NestJS serverless 后端，不新建 `/web/` 前缀 |

## 整体架构

```
用户浏览器 (ClawDesk 官网)
    │
    ├── 1. 浏览 Pricing 页 → 选择档位
    ├── 2. 点击"立即订阅" → 跳转 Login 页
    ├── 3. 手机号验证码登录 → CloudBase SDK → 获得 JWT
    ├── 4. 调用 POST /auth/sync → 同步到本地 MySQL
    ├── 5. 调用 POST /order/create → 创建订单，获得支付二维码 HTML
    ├── 6. Checkout 页 iframe 嵌入二维码 → 用户扫码支付
    ├── 7. 前端 3 秒轮询 GET /order/:id/status
    │
NestJS Serverless 后端 (已部署在腾讯云 CloudRun)
    │
    ├── POST /auth/sync           (已有，复用)
    ├── POST /order/create         (已有，复用)
    ├── GET  /order/:id/status     (已有，复用)
    ├── POST /order/notify/alipay  (已有，复用)
    │
    新增:
    ├── GET  /api/v1/plans         (公开，返回档位配置)
    ├── CORS 配置                   (允许官网域名)
    ├── ALIPAY_RETURN_URL 环境变量  (可选，支付成功跳回官网)
```

## 页面设计

### 新增页面路由

| 路由 | 页面 | 说明 |
|------|------|------|
| `/pricing` | PricingPage | 展示订阅档位和充值包 |
| `/login` | LoginPage | 手机号验证码登录 |
| `/checkout` | CheckoutPage | 支付二维码 + 轮询等待 |
| `/checkout/success` | CheckoutSuccessPage | 支付成功确认 |

### Pricing 页面

采用经典三列卡片布局：

- **三列订阅卡片**：Lite（¥69/月）、Pro（¥159/月，推荐标签）、Max（¥599/月）
- **月付/年付切换开关**
- **充值包横条**：¥30（3,000积分）、¥98（11,000积分）、¥198（25,000积分，推荐）、¥300（42,000积分）
- 每个档位/充值包有"立即订阅/充值"按钮
- 点击按钮时：未登录 → 跳转 `/login`，已登录 → 跳转 `/checkout`

### Login 页面

居中卡片式设计，仅支持手机号验证码登录：

- 手机号输入框
- "获取验证码"按钮（60秒倒计时）
- 验证码输入框
- "登录"按钮
- 底部提示："还没有账号？登录时将自动创建"

登录流程：
1. 用户输入手机号，点击获取验证码
2. CloudBase SDK 发送 SMS
3. 用户输入验证码，点击登录
4. `app.auth().signInWithPhoneAndVerifyCode(phone, verifyCode)` → 获得 access_token
5. 调用 `POST /auth/sync` → 同步到本地 MySQL
6. 存储 access_token 到 localStorage
7. 跳转到 Checkout 页

### Checkout 页面

居中卡片式设计：

- **订单摘要**：档位名称、积分、平台账号数、价格
- **支付二维码**：iframe 嵌入支付宝返回的 HTML（`sandbox="allow-scripts"`）
- **等待状态**：3 秒轮询 `/order/:id/status`，显示"等待支付中..."
- **倒计时**：订单有效期 15 分钟
- **取消链接**：取消订单返回 Pricing 页

### Checkout Success 页面

- 成功图标 + "支付成功！"标题
- 订阅摘要卡片：档位、积分余额、平台账号数、有效期
- "下载客户端开始使用"按钮
- 提示："订阅权益在客户端内自动生效"

### 官网导航改动

- Header 导航栏新增 "Pricing" 链接（在 Features 后面）
- Hero 区新增 "查看定价 →" 按钮（与"免费下载"并列）

## 后端改动

### CORS 配置

在 `serverless/src/main.ts` 中新增：

```typescript
app.enableCors({
  origin: [process.env.WEBSITE_URL || 'https://marketingclaw.com'],
  methods: ['GET', 'POST'],
  credentials: true,
});
```

约 3 行代码。

### 新增 `/api/v1/plans` 端点

新建 `PlansController`，从 `tier-config.ts` 返回档位配置数据：

```typescript
@Controller('api/v1/plans')
export class PlansController {
  @Get()
  @Public()
  getPlans() {
    return {
      tiers: SUBSCRIPTION_TIERS,   // lite-month, lite-year, pro-month, ...
      topups: TOPUP_PACKAGES,       // topup-30, topup-98, ...
    };
  }
}
```

约 1 个 Controller 文件 + 1 个方法。公开端点，无需登录。

### Alipay return_url 可选配置

在 `env.validation.ts` 中新增可选环境变量 `ALIPAY_RETURN_URL`，指向官网 Checkout Success 页 URL。支付成功后支付宝可跳回官网（但主要依赖轮询，return_url 是增强体验的可选功能）。

### 不改动的部分

- 客户端 `/api/`、`/auth/`、`/order/` 路由不变
- 数据库表结构不变（orders、subscriptions、users 表都复用）
- 支付宝商户号和证书不变
- PaymentService、AuthService、SubscriptionService 不变

## 官网前端改动

### 新增依赖

- `@cloudbase/js-sdk` — CloudBase SDK，用于手机号验证码登录

### 新增模块

| 文件 | 说明 |
|------|------|
| `src/pages/PricingPage.tsx` | Pricing 页面组件 |
| `src/pages/LoginPage.tsx` | 登录页面组件 |
| `src/pages/CheckoutPage.tsx` | 支付页面组件 |
| `src/pages/CheckoutSuccessPage.tsx` | 支付成功页组件 |
| `src/hooks/useAuth.ts` | CloudBase 认证 hook（init、login、getToken） |
| `src/lib/api.ts` | API 请求模块（JWT 管理、错误处理、轮询封装） |
| `src/lib/plans.ts` | 档位数据类型定义和获取逻辑 |

### 修改模块

| 文件 | 改动 |
|------|------|
| `src/App.tsx` 或路由文件 | 新增 4 个页面路由 |
| Header 组件 | 新增 "Pricing" 导航链接 |
| Hero 组件 | 新增 "查看定价 →" 按钮 |

## 安全防护

| 防护项 | 实现方式 |
|--------|----------|
| CORS 白名单 | 只允许官网域名，阻止其他来源 |
| JWT 认证 | 所有支付相关 API 需带有效 CloudBase JWT |
| 支付回调验签 | 已有 RSA2 签名验证，无需改动 |
| 支付宝 iframe | `sandbox="allow-scripts"` 限制权限 |
| Rate limiting | 登录 5次/分钟/IP，下单 3次/分钟/用户 |
| 积分防超扣 | 已有 SELECT FOR UPDATE 事务锁，无需改动 |

## 错误处理

| 场景 | 处理 |
|------|------|
| 登录失败 | 展示 CloudBase SDK 错误信息（手机号格式、验证码过期等） |
| 创建订单失败 | 展示后端错误信息，引导重试 |
| 支付超时 | 二维码 15 分钟有效期，超时后提示"订单已过期，请重新下单" |
| 支付回调延迟 | 轮询最多 3 分钟，超时后提示"支付确认中，可在客户端查看" |
| 网络中断 | 轮询自动重试，断线期间不跳转 |
| 验证码重发 | 60 秒倒计时，防止频繁请求 |

## 不做的事（YAGNI）

- ❌ 微信支付 — 当前只需支付宝，微信支付仅保留在客户端
- ❌ 邮箱/微信登录 — 仅手机号验证码
- ❌ 用户注册页面 — 登录即注册（CloudBase 自动创建）
- ❌ 订单历史页面 — 用户可在客户端查看
- ❌ 自动续费管理 — 仅在客户端内操作
- ❌ 升级订单 — 仅在客户端内操作
- ❌ 退款流程 — 仅在客户端内操作
