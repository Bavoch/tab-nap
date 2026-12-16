# TabNap 开发约束

这是一个 Manifest V3 Chrome 扩展，使用 Chrome 原生 Tab Groups、discard、alarms 和本地存储管理休眠标签页。

- 先阅读本文件，再阅读根目录 `README.md`。
- 继续使用原生 Chrome Extension API 和现有纯 JavaScript 结构，不为简单的标签管理逻辑引入框架或后端。
- 修改休眠规则、保护条件、白名单、国际化、权限或发布流程后必须同步更新 README.md。
- 扩展权限和隐私说明必须与 `manifest.json` 和实际代码一致；不能宣称未验证的隐私行为。
- 不要加入远程数据收集或账号系统，除非用户明确要求；密钥不得写入代码或文档。

```bash
npm run build
git diff --check
```

构建通过后，应在 Chrome `chrome://extensions` 中重新加载扩展验证关键流程。
