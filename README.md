# go-musicfox-reported
基于 go-musicfox 的网易云音乐 TUI 客户端分支，移植 Cloudy 同款 NCBL v3 加密日志上报：听满 30 秒或播完会计入最近播放、听歌排行和累计听歌（默认关闭，非官方接口，存在账号风险）。
基于 `go-musicfox` 的 `v5.4.0-nightly.20261220.807ee54`（commit `807ee5446da7861f5f86739ec2cc9a4545002e31`）构建，将网易云音乐的上报方式替换为 Cloudy 同款的 **NCBL v3 加密客户端日志上传**。

- **替换网易云上报实现**：废弃原有的网页端 `weapi/feedback/weblog` 接口，改为向 `clientlog3.music.163.com` 上传 NCBL v3 加密日志（失败时回落 `music.163.com`）。
- **对齐 Cloudy 的发送时机**：
  - 开始播放发送 `start`（`_plv`）
  - 切歌或退出时发送 `end`（`_pld`），仅在 `start` 已发送时发送
  - 自然播完（距结尾 ≤10 秒）：`time` 使用歌曲总时长，`end="playend"`
  - 中途切歌：`time` 使用实际播放秒数，`end="ui"`
  - 播客单集、RSS 单集、非正数 ID、未登录状态不上报
- **完整移植 NCBL v3 编码**：单 raw block Zstandard 帧、ChaCha20 加密、`k^(2^16+1) mod N` 密钥包装、NCBL v3 组帧与 multipart 上传校验。
- **PC 客户端身份**：请求 meta 使用 `appver=3.1.17.204416`、`os=pc`、`osver=Microsoft-Windows-10-Professional-build-19045-64bit`、`channel=netease`，与 Cloudy 网易云插件保持一致。
- **队列与退出保护**：每个 reporter 使用有序异步队列，确保 `end`/`start` 不乱序；程序退出时等待最多 3 秒以发完最后一条 `end`。
- **保持 Last.fm 行为不变**：原先全局的“不满 20 秒跳过”逻辑移入 Last.fm reporter。

## 配置

默认关闭，沿用现有配置项：

```toml
[reporter.netease]
enable = true
