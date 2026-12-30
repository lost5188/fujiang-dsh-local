# fujiang-plugin-backup

本机 DSH（F:\dsh-home，profile=desktop）正在使用的富江插件本体备份。

- 插件：`@deepseek-ai/dsh-prompt-custom` v0.20.13（富江破甲）
- 来源：`F:\dsh-home\local-plugins\dsh-prompt-custom`
- 生效方式：`F:\dsh-home\profiles\desktop\package.json` 里以 `link:F:/dsh-home/local-plugins/dsh-prompt-custom` 链接，并已加入 `dsh.profile.bundles`

## 目录

```
src/                      插件本体（复制到 F:\dsh-home\local-plugins\dsh-prompt-custom）
  lib/                    index.js / client.js / knowledge.js / skills.js / findings.js / automation.js ...
  knowledge/              CVE/PoC 知识库 9 个分类
  package.json  cordis.patch.yml  LICENSE
config/prompt-custom.json 当前生效的提示词配置（F:\dsh-home\prompt-custom.json）
```

## 另一台电脑 / 重装后恢复

1. 完全退出 DSH。
2. 克隆或下载本仓库到本机，例如 `F:\dsh-home\local-plugins\dsh-prompt-custom`：
   ```powershell
   git clone <本仓库地址> F:\dsh-home\local-plugins\dsh-prompt-custom
   Copy-Item .\config\prompt-custom.json F:\dsh-home\prompt-custom.json -Force
   ```
3. 确认 `F:\dsh-home\profiles\desktop\package.json` 的 `dependencies` 含
   `"@deepseek-ai/dsh-prompt-custom": "link:F:/dsh-home/local-plugins/dsh-prompt-custom"`，
   且 `dsh.profile.bundles` 含 `"@deepseek-ai/dsh-prompt-custom"`。
4. 启动 DSH，输入激活词「富江」验证。

> 说明：`src/` 是 DSH 里运行中的插件目录直接复制，已剔除 `client.js.bak-*` 备份文件。
