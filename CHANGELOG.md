# CHANGELOG

## [v0.1] - 2026-08-12

### 品牌定制（ZBot 改版）

#### 1. 顶部导航栏 — 左上角品牌替换
- **文件**：`frontend/src/components/layout/index.vue`
- 将 `SQLBot` 文字替换为 `ZBot`
- 新增 logo 图片（`resource/logo_tiny.png` → `frontend/src/assets/logo_tiny.png`），与品牌名并排展示

#### 2. 用户菜单（左下角 Person 弹出层）
- **文件**：`frontend/src/components/layout/Person.vue`
- 去掉语言列表中的 **韩语**（`한국인 / ko-KR`）
- 「帮助」链接：原跳转 `https://dataease.cn/sqlbot/`，改为**仅在配置了自定义地址时才跳转，否则不打开任何链接**

#### 3. 「关于」对话框
- **文件**：`frontend/src/components/about/index.vue`
- 顶部图片区域替换为 `logo_tiny.png` + `ZBot` 品牌名
- 版本号固定显示 **v0.1**
- 版权信息改为 **版权所有 © 技术装备公司**
- 移除 License 相关字段展示（授权公司、到期时间、序列号、备注、License 上传入口等）

#### 4. 登录页
- **文件**：`frontend/src/views/login/index.vue`
- 移除左侧背景图（`login-image-content` 区块及宽度响应逻辑）
- 登录框居中展示（不再分左图+右表单的两栏布局）
- 顶部 logo 替换为 `logo_tiny.png`，标题改为 **ZBot**
- 页面底部新增版权信息：**版权所有 © 技术装备公司**

#### 5. 全站 SQLBot → ZBot 品牌替换（补充）
- **i18n**：`zh-CN.json`、`zh-TW.json`、`en.json`、`ko-KR.json` 中所有用户可见文案
- **默认配置**：`appearance.ts`、`chatConfig.ts`、`utils.ts` 页面标题默认值
- **环境变量**：`.env.development`、`.env.production` 中 `VITE_APP_TITLE`
- **页面组件**：聊天欢迎语、工作台问候语、外观设置/参数设置默认值
- **侧边栏布局**：`LayoutDsl.vue` 统一使用 `logo_tiny.png` + `ZBot` 品牌名
- **favicon**：默认图标改为 `public/logo_tiny.png`
- **后端默认**：`chat_model.py` 中 `sqlbot_name` 默认值改为 `ZBot`

> 说明：函数名、CSS 类名、事件名等内部标识（如 `getSQLBotAddr`）保持不变，不影响用户界面显示。
