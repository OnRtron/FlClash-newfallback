# FlClash 0.9.7+newfallback

基于 FlClash 0.9.7 的第三方 Windows x64 修改版，为 `fallback` 策略组增加「故障转移后不自动回切」。当前节点探测超时才触发自动切换，原节点恢复后继续使用切换到的节点。

## 下载与安装

[查看 GitHub Release](https://github.com/OnRtron/FlClash-newfallback/releases/tag/v0.9.7%2Bnewfallback)

| 下载 | 使用方法 |
| --- | --- |
| [Windows x64 安装包](https://github.com/OnRtron/FlClash-newfallback/releases/download/v0.9.7%2Bnewfallback/FlClash-0.9.7%2Bnewfallback-windows-amd64-setup.exe) | 下载后运行安装程序，按向导完成安装。 |
| [Windows x64 便携 ZIP](https://github.com/OnRtron/FlClash-newfallback/releases/download/v0.9.7%2Bnewfallback/FlClash-0.9.7%2Bnewfallback-windows-amd64-portable.zip) | 完整解压到一个文件夹，运行其中的 `FlClash.exe`。 |
| [SHA-256 校验清单](https://github.com/OnRtron/FlClash-newfallback/releases/download/v0.9.7%2Bnewfallback/FlClash-0.9.7%2Bnewfallback-SHA256SUMS) | 用于核对安装包和便携 ZIP 的完整性。 |

更新前可先备份配置。启动新版前，请先退出正在运行的 FlClash。

## 自动切换规则

| 探测结果 | 策略组行为 |
| --- | --- |
| 当前节点通过探测 | 保持当前节点，即便其他节点延迟更低。 |
| 当前节点超时，且有可用候选 | 按组内顺序切换到本轮第一个通过探测的节点。 |
| 当前节点超时，且没有可用候选 | 保持当前选择，后续继续探测。 |
| 原节点恢复 | 保持切换后的节点，直到当前节点超时或用户手动选择。 |

探测通过各节点访问测速链接，延迟来自 HTTP 请求。连接拒绝等立即报错会记录为失败，只有当前节点探测超时才会触发自动切换。检测和切换由内置 Concord 核心执行，无需安装 Node.js。

## 配置方法

### 在界面中设置

1. 打开「配置」的自定义编辑界面，新建或编辑一个策略组，将类型设为 `fallback`，按切换优先级添加候选节点。
2. 在「选项」中开启「故障转移后不自动回切」。如需调整，通过「添加设置项」修改「测试间隔」「超时」和「使用时测试」。
3. 保存并应用配置。让需要容灾的流量规则指向这个组，或在上级策略组中选中它。

粘性故障转移默认每 **4 秒**探测一次，单次超时阈值为 **3000 毫秒**。「使用时测试」默认关闭，策略组闲置时也会探测。已有的显式设置以该组的配置为准。

### YAML 示例

把下面的组条目合并到现有的 `proxy-groups` 列表。配置已有 `proxy-groups:` 时，从 `- name:` 那一行开始复制并保留缩进。将示例节点名改为订阅里的实际名称，旗帜、大小写和空格也要一致。

```yaml
proxy-groups:
  - name: 日本自动容灾
    type: fallback
    sticky: true
    url: https://www.gstatic.com/generate_204
    interval: 4
    timeout: 3000
    lazy: false
    proxies:
      - "🇯🇵Japan 01"
      - "🇯🇵Japan 02"
      - "🇯🇵Japan 03"
      - "🇯🇵Japan 04"
```

可直接修改 `interval`（秒）和 `timeout`（毫秒）。`lazy: false` 表示策略组闲置时也继续探测。

## 源码与构建

[下载对应源码和构建说明](https://github.com/OnRtron/FlClash-newfallback/releases/download/v0.9.7%2Bnewfallback/FlClash-0.9.7%2Bnewfallback-source.zip)

源码归档包含修改后的 FlClash、Concord 及所用子模块，按上游 GPLv3 许可分发。发行包沿用上游的 Windows 安装模板和 ZIP 打包代码。此版核心及辅助服务使用 GNU 工具链编译，上游 CI 使用 MSVC。[上游 FlClash v0.9.7](https://github.com/concord-net/FlClash/releases/tag/v0.9.7)
