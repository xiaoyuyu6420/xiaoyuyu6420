<picture>
  <source media="(max-width: 560px)" srcset="assets/profile-compact.png">
  <img src="assets/profile.png" width="100%" alt="Hi, I’m 枭钰钰 (@xiaoyuyu6420). AI integrations and developer tools. Go, Python, Rust and TypeScript.">
</picture>

I build integrations for AI coding tools. I’m open to paid work on model APIs, data sync and backup recovery.

独立开发者，专注模型接入、故障排查和备份恢复。

### [CC Switch](https://github.com/farion1231/cc-switch) · ZCode 接入与增量同步

I built an early ZCode integration. The team thanked me in the **[v4.0.44 release notes](https://github.com/farion1231/cc-switch/releases/tag/v4.0.44#致谢)** and listed me as a [co-author of the v4 rewrite](https://github.com/farion1231/cc-switch/commit/d26be6ecb427eea08417796ce85a6bfe77d3c9b9).

> In my [macOS test](https://github.com/farion1231/cc-switch/pull/5644#issuecomment-5355906322), the first sync imported **431** usage records. The next sync added just **2** new records. I also [tested the import on Windows 11](https://github.com/farion1231/cc-switch/pull/5644#issuecomment-5367664585).

[Original PR #5644](https://github.com/farion1231/cc-switch/pull/5644) · [Merged rewrite #9824](https://github.com/farion1231/cc-switch/pull/9824)

### [New API](https://github.com/QuantumNous/new-api) · Vertex AI 请求排错

I traced a Vertex AI 404 to a missing project ID in the request URL. I fixed the Go adapter so it includes the ID when configured and still supports express mode without one.

[Merged PR #6330](https://github.com/QuantumNous/new-api/pull/6330) · [Global, streaming and express-mode tests](https://github.com/QuantumNous/new-api/blob/a0bf6a8a412764bc296a8e27cf8c4aaa3f3f0ed9/relay/channel/vertex/adaptor_api_key_url_test.go#L12-L62)

### [AstrBot](https://github.com/AstrBotDevs/AstrBot) · 模型用量统计

AstrBot counted a 100-token Gemini prompt as **130** when 30 tokens came from cache. I fixed the double count and covered the [100-token case](https://github.com/AstrBotDevs/AstrBot/blob/5ad953611f9bd1a093c128fc8548bd657412c05e/tests/test_gemini_source.py#L134-L150) with a regression test. I also fixed missing Anthropic cache writes in streaming and non-streaming usage reports.

[Gemini #9880](https://github.com/AstrBotDevs/AstrBot/pull/9880) · [Anthropic #9881](https://github.com/AstrBotDevs/AstrBot/pull/9881) · [Streaming tests](https://github.com/AstrBotDevs/AstrBot/blob/9adf05abafb42f454de9c7aae4fa1c96f4a468a0/tests/test_anthropic_source.py#L48-L77)

### [dsh-backup](https://github.com/xiaoyuyu6420/dsh-backup) · 备份与恢复

I maintain this backup plugin for DeepSeek Harness. When a locked diagnostic log interrupted Windows backups, I added a targeted retry. A failure to read a required file [still stops the backup](https://github.com/xiaoyuyu6420/dsh-backup/blob/1237ac954cabc5565049e1cdfd022d7317598047/scripts/backup-tar.test.mjs#L300-L305).

[Issue #149](https://github.com/xiaoyuyu6420/dsh-backup/issues/149) · [Merged fix #150](https://github.com/xiaoyuyu6420/dsh-backup/pull/150) · [English quick start](https://github.com/xiaoyuyu6420/dsh-backup/blob/main/README.en.md) · [中文文档](https://github.com/xiaoyuyu6420/dsh-backup/blob/main/README.md)

<details>
<summary>More projects · 其他作品</summary>

- [AnyKey AI](https://github.com/xiaoyuyu6420/anykey-ai) · AI keyboard shortcuts
- [shiping](https://github.com/xiaoyuyu6420/shiping) · Short video production workflow
- [ScanForge](https://github.com/xiaoyuyu6420/scanforge) · Android 3D scanning
- [Agent Deck](https://github.com/xiaoyuyu6420/agent-deck) · macOS console for coding agents

</details>
