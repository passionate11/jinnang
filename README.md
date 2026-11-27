# 锦囊（Jinnang）· Claude Code 安装包

锦囊给现有的 Claude Code 加上可选的云端顾问。先确认 Claude Code 已经能正常对话，并安装 Node.js 24 或更新版本。macOS 和 Linux 使用终端，Windows 使用 Git Bash。

```bash
( set -o pipefail; jinnang_dir=$(mktemp -d) || exit 1; trap 'rm -r -- "$jinnang_dir"' EXIT; curl -fsSL 'https://github.com/passionate11/jinnang/releases/download/jinnang-cc-v1/jinnang-cc.tar.gz' | tar -xzf - -C "$jinnang_dir" && node "$jinnang_dir/scripts/install.ts" --only claude-code )
```

首次安装时按向导填写你自己的顾问接口地址、模型名和 API Key。已有配置时可以用 `jinnang configure` 修改顾问。重新打开 Claude Code，在新会话输入 `/jinnang` 选择顾问。启用后，咨询所需的会话上下文会发送到你选定的顾问接口。

[下载和 SHA-256 校验文件](https://github.com/passionate11/jinnang/releases/tag/jinnang-cc-v1)
