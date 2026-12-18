<picture>
  <source media="(max-width: 560px)" srcset="assets/profile-compact.png">
  <img src="assets/profile.png" width="100%" alt="Hi, I’m 枭钰钰 (@xiaoyuyu6420). AI integrations and developer tools. Go, Python, Rust and TypeScript.">
</picture>

## Remote work

**接远程开发小单，也接后续维护。** 模型接口报错、Python / Go 排错、重复同步、备份恢复，都可以先从一个能复现的问题做起。

首单可以单独付费验收。动手前一起定好范围、费用和验收样例。比如同一批数据导入两次，第二次应新增 0 条。交付包括复现步骤、修复补丁和可重复运行的回归测试。

**Open to paid remote projects and maintenance.** I debug model APIs, Python and Go services, data sync and recovery. We can start with one paid fix, agree on a test case up front, and check the result against the original failure.

[Discuss a project · 公开留言](https://github.com/xiaoyuyu6420/xiaoyuyu6420/issues/new?title=%5BProject%5D%20&body=Public%20thread%20%C2%B7%20%E5%85%AC%E5%BC%80%E7%95%99%E8%A8%80%E3%80%82Please%20use%20a%20synthetic%20example.%20%E8%AF%B7%E4%BD%BF%E7%94%A8%E6%A8%A1%E6%8B%9F%E7%A4%BA%E4%BE%8B%EF%BC%8C%E4%B8%8D%E8%A6%81%E8%B4%B4%E5%AF%86%E9%92%A5%E3%80%81%E6%97%A5%E5%BF%97%E5%8E%9F%E6%96%87%E3%80%81%E5%AE%A2%E6%88%B7%E8%B5%84%E6%96%99%E6%88%96%E7%A7%81%E4%BA%BA%E8%81%94%E7%B3%BB%E6%96%B9%E5%BC%8F%E3%80%82%0A%0AProblem%20%2F%20%E9%81%87%E5%88%B0%E7%9A%84%E9%97%AE%E9%A2%98%0A%0AExpected%20result%20%2F%20%E6%9C%9F%E6%9C%9B%E7%BB%93%E6%9E%9C%0A%0APublic%20project%20link%2C%20if%20any%20%2F%20%E5%85%AC%E5%BC%80%E9%A1%B9%E7%9B%AE%E9%93%BE%E6%8E%A5%EF%BC%88%E5%8F%AF%E9%80%89%EF%BC%89%0A) — Share the symptom and expected result only. 请勿公开密钥、原始日志、客户资料或私人联系方式。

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
