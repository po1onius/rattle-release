# Rattle · Linux x86-64-v3

本仓库提供 [Rattle 编译器](https://github.com/anthropics/rattle)的非官方预编译版本。请从 [Releases](https://github.com/po1onius/rattle-release/releases) 下载。标签按发布日期命名，未核实二进制对应的上游提交。

运行环境为 Linux 和支持完整 [x86-64-v3 指令集](https://github.com/anthropics/rattle/blob/3237c1496bb7566637d2bacf51c67d8c984d4e56/rattle/docs/THREAT_MODEL.md#the-machine)的处理器。上游将 Rattle 标为研究预览，建议在隔离环境中使用，避免处理不可信代码。

## 下载并校验

以下命令将文件下载到当前目录，校验通过后显示编译器帮助。

```sh
(
  set -eu
  url=https://github.com/po1onius/rattle-release/releases/download/v2026.12.22
  curl -fLO "$url/rattle-linux-x86-64-v3"
  curl -fL "$url/SHA256SUMS?download=1" -o SHA256SUMS
  sha256sum -c SHA256SUMS
  chmod +x rattle-linux-x86-64-v3
  ./rattle-linux-x86-64-v3 --help
)
```

## 许可与致谢

Rattle © 2026 Anthropic PBC。参见上游的 [LICENSE](LICENSE)、[NOTICE](NOTICE) 和[第三方许可与声明汇总](THIRD_PARTY_NOTICES.txt)。
