# AIBuilder 开发事项

你必须遵守以下规则：

## 协议与兼容
- 1. 自然语言生成 ErisPulse 模块/适配器源码的静态站（builder.erisdev.com，GitHub Pages + CNAME）：无构建步骤，ES Modules 须经 HTTP 服务预览
- 2. 生成链路：OpenAI 兼容 API 生成代码 → 文档经 ErisPulse MCP Server（mcp.erisdev.com）实时检索 → 浏览器内 ErisPulse 实例（Pyodide/WebAssembly）试运行 → ZIP 打包下载；各环节契约不得静默变更
- 3. `assets/vendor/pyodide/` 为锁版本 vendored 资产（0.28.3 + wheel 集）：升级须整体回归浏览器内运行与打包，不混入未验证 wheel
- 4. 生成代码在 Web Worker 沙箱（sandbox-worker.js）执行，与宿主页面隔离；API 密钥由用户提供、仅发往其配置的 OpenAI 兼容端点，不硬编码、不写日志、不发往其他后端

## 代码与测试
- 5. 前端文案集中在 assets/js/i18n.js，五语言键表同步，缺语言回落 en；行为参数（超时/重试/上限）集中定义，不散落硬编码
- 6. 注释只写客观事实，不写设计缘由与历史叙事；生成模板须符合组织仓库规范（入口点注册、ConfigClass/I18nClass 骨架），不产出绕过 sdk 门面的示例
- 7. 修 bug 先有复现；异常路径与正常路径同等对待；生成失败/沙箱错误向用户结构化展示，不静默吞掉

## 文档与发布
- 8. README 分语言（英 README.md + 中 README.zh-CN.md + 繁中/日/俄），简洁事实式；贡献约定见 CONTRIBUTING.md
- 9. 用户可感知变更记净差异，不记过程；页面资源变更注意浏览器缓存失效

## 提交信息
- 10. 一行主题：Conventional Commits 类型前缀 + 中文概述；禁括号副标题、禁过程状态注记；细节归 CHANGELOG