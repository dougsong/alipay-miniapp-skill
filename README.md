# 支付宝小程序开发 Skill

一个面向 AI 编程助手 / 终端 Agent 的支付宝小程序开发 Skill（`alipay-miniapp-dev`），驱动 `alipay-cli miniapp` 完成支付宝小程序从创建到上架的完整生命周期。

本 Skill 抽取自支付宝开放平台官方插件 `alipay-onboarding`（v0.0.7）的 `miniapp-publish` 子 Skill，将「小程序开发 / 发布 / 管理」部分整理为独立可安装的 Skill。

## 能力范围

- **创建小程序**：`app create`（含名称、logo、类目、客服信息等基础信息）
- **接口加签**：引导使用官方密钥工具生成 RSA2 密钥对，`config keysign` 生成核身页，扫码核身后平台自动写入公钥并校验
- **基础配置**：基础信息修改 `info set`、隐私政策 `privacy create/get/cancel`、类目查询 `category ls/require`、安全域名 `safedomain add/delete/ls`
- **上传构建**：`upload`（source_afts / template 模式）、`build status`；开发版本数量上限时可查询并确认删除 `INIT` 版本后重试
- **体验版**：`experience create/get/cancel`
- **提审**：`audit submit/status/cancel/withdraw`，含隐私 / 类目 / 基础信息 / 安全扫描等前置校验说明
- **发布与版本管理**：`publish gray` / `publish online` / `publish gray cancel`、`version ls/show/offline/rollback/delete`
- **备案**：`icp submit/status/revoke`
- **成员与插件**：`member invite/remove/list`、`plugin ls/self/other/subscribe`、`product catalog/ls/detail`
- **安全约束**：8 类不可逆操作（正式上架、灰度上架、取消灰度、下架、回滚、删除小程序、删除开发版本、备案撤销）执行前必须以温馨提示取得用户明确 `yes`；不生成、不接收私钥，仅接受公钥输入

## 目录结构

```
alipay-miniapp-dev-skill/
├── README.md
└── alipay-miniapp-dev/
    ├── SKILL.md                         # 主入口：路由、主链流程图、全局规范、命令一览
    ├── commands.md                      # 46+ CLI 命令详情与 CLI ↔ MCP 映射
    ├── appendix/
    │   ├── dangerous-op-confirm.md      # 不可逆操作温馨提示确认规范
    │   ├── o-station-routing.md         # 隐私 / 备案页面双模式处理
    │   ├── param-schemas.md             # miniapprelease.* 字段级入参 schema 与示例
    │   └── security-and-identity.md     # 接口加签交互、身份授权、密钥安全红线
    └── references/
        └── alipay-cli.md                # AlipayCLI 通用参考（安装 / 认证 / MCP / 诊断）
```

## 前置条件

1. 终端可执行 `alipay-cli`：

   ```bash
   curl -fsSL https://opengw.alipay.com/alipaycli/install | bash
   alipay-cli version
   ```

2. 具备 `miniapp:all` scope 的 OAuth 授权（写类操作必需）：

   ```bash
   alipay-cli diagnose auth --json
   alipay-cli auth login --scope miniapp:all --json
   ```

   若已登录但 scope 不足（如仅 `app:write`），需先 `alipay-cli auth logout` 再重新登录授权，否则会沿用旧的低 scope token。

3. 开发上传阶段还需本机可用的 `minidev` 客户端工具（`dev init` / `dev preview` 由 minidev 实现）。

## 安装

将 `alipay-miniapp-dev` 目录复制到你的 Agent / 客户端的 skills 目录，例如：

```bash
# Qoder
cp -r alipay-miniapp-dev ~/.qoder-cn/skills/

# Claude Code
cp -r alipay-miniapp-dev ~/.claude/skills/
```

或直接克隆：

```bash
git clone <repo-url> ~/.qoder-cn/skills/alipay-miniapp-dev
```

安装后目录名应与 `SKILL.md` 中的 `name: alipay-miniapp-dev` 一致。

## 使用示例

在对话中直接描述目标即可，例如：

- 「帮我创建一个支付宝小程序，名称叫茶语时刻，并完成接口加签」
- 「把小程序 `2021000000000001` 的 `1.2.3` 版本灰度发布到 20%」
- 「查询这个小程序的提审状态和备案状态」
- 「上传当前目录的前端构建产物，创建体验版」

Skill 会自动推进主链（创建 → 加签 → 配置 → 上传构建 → 体验版 → 提审 → 灰度/正式上架 → 日常管理），仅在扫码核身、浏览器完成隐私/备案、被邀请人确认等 human-only 节点暂停等待你操作；遇到不可逆操作会先说明影响并等你回复 `yes`。

## 注意事项

- 公钥私钥属敏感信息：本 Skill 不会生成密钥，也不会接收私钥。请前往 [支付宝开放平台密钥生成工具](https://opendocs.alipay.com/common/02kipk) 生成 RSA2 密钥对，仅将应用公钥提供给 Skill。
- 不可逆操作（正式上架、灰度上架、取消灰度、下架版本、版本回滚、删除小程序、删除开发版本、备案撤销）仅在 Skill 驱动流程内会二次确认；不要绕过 Skill 直接手敲对应 CLI 命令。
- 未完成备案的小程序上架后默认受限发布（50 人/天），完成备案后解除。
- 灰度比例只升不降，上限 50%；同一时刻仅支持一个灰度版本和一个审核中版本。

## 来源说明

本 Skill 内容整理自支付宝开放平台官方插件 `alipay-onboarding` v0.0.7 的 `miniapp-publish` 子 Skill 及其依赖的 `alipay-cli.md` 公共参考，仅做独立打包与入口适配，业务规则与命令说明以支付宝开放平台官方文档与 `alipay-cli` 实际输出为准。
