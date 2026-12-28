# FlClash newfallback

[下载 Windows x64 发布包、使用说明及对应源码](https://github.com/OnRtron/FlClash-newfallback/releases/tag/v0.9.7%2Bnewfallback)

## FlClash 0.9.7+newfallback

基于 FlClash 0.9.7 的第三方 Windows x64 修改版，新增粘性故障转移。在 `fallback` 策略组开启 `sticky: true` 后，当前节点探测超时才会自动切换。核心按组内顺序选择本轮第一个通过探测的节点，原节点恢复后继续使用切换后的节点。

## 下载和配置

- **安装版** `windows-amd64-setup.exe`，下载后按安装向导操作。
- **便携版** `windows-amd64-portable.zip`，完整解压后运行 `FlClash.exe`。
- **校验清单** `SHA256SUMS`，用于核对两个发行包。
- **中文使用说明** `flclash-0.9.7-newfallback.html`，下载后在浏览器中打开。内含界面步骤和四节点 YAML 示例。

在自定义配置中将策略组类型设为 `fallback`，加入需要参与切换的节点，然后打开「故障转移后不自动回切」。默认每 4 秒进行一次 HTTP 探测，超时阈值为 3000 毫秒。配置后将流量规则或上游策略组指向这个策略组。

上游安装模板和 ZIP 打包代码用于生成本版发行包。本地修改的核心与辅助服务使用 Windows x64 GNU 工具链编译。两个发行包的文件清单、内容一致性和 SHA-256 已验证。

## 对应源码

同一 Release 附带源码归档，包含修改后的 FlClash、Concord、所用子模块和构建说明。项目按上游 GPLv3 许可分发。

[上游 FlClash 0.9.7](https://github.com/concord-net/FlClash/releases/tag/v0.9.7)
