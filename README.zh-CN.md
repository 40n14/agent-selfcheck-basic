# agent-selfcheck-basic（基础版）

[English](README.md)

面向**本机小模型**的 AI 助手只读自检工具。脚本检查本机上各 AI 助手（Claude Code、Codex、Gemini CLI、Cursor、OpenCode、Windsurf、DeepSeek Harness，以及共用的 `~/.agents` 文件夹）的说明文件、记忆笔记、技能、定时任务和配置，生成一份报告，不做任何修改。

本仓库是 [agent-selfcheck](https://github.com/40n14/agent-selfcheck) 的基础版。两版使用同一个脚本，区别仅在说明文件：基础版的说明较短（约 3 KB，完整版为 11 KB），适合上下文窗口较小的模型加载；检查范围也限于小模型能稳定完成的部分。

| | 基础版 | 完整版 |
|---|---|---|
| 脚本自身的检查：坏路径、索引缺漏、重复、过大的文件、残留 | 有 | 有 |
| 模型判断带旧日期的句子（每句答一个词） | 有 | 有 |
| 模型通读全部文件、跨文件比对 | 无 | 有 |
| 在副本上准备修改，交人审核 | 无 | 有 |

## 脚本驱动模式

将模型挂载在本机的 OpenAI 兼容接口上，然后执行以下命令：

```
python scripts/selfcheck.py run --api http://127.0.0.1:5001/v1 --model "<模型名>" --lang zh
```

Windows 上将 `python` 替换为 `py`。脚本扫描本机的助手配置，将每一条带旧日期的语句单独发给模型（模型只需回答一个词），最后生成 `report.md`。模型仅接触到这些单独的语句。

本技能以 DeepSeek flash 1017 为基准校准。小模型的判断准确度可能偏低，可通过添加 `--probe` 参数先行验证：用 20 条样例进行一轮摸底测试（小模型上耗时约 10 至 20 分钟）。摸底测试为可选项，默认关闭；结果按 `--model` 名称存储，90 天内复用。不做摸底测试时，模型的回答仍会被采用，报告中会注明未经验证。

常见地址：

| 服务端 | 地址 |
|---|---|
| KoboldCpp | `http://127.0.0.1:5001/v1` |
| llama.cpp server | `http://127.0.0.1:8080/v1` |
| Ollama | `http://127.0.0.1:11434/v1` |
| LM Studio | `http://127.0.0.1:1234/v1` |

- 地址须指向本机，因为助手笔记中的语句会被发送至该地址。如需使用其他机器，请自行添加 `--allow-remote`。
- 若接口要求密钥，将密钥存入环境变量，然后传入变量的**名称**：`--api-key-env MY_KEY_VAR`。
- 具有推理能力（思考后作答）的模型需要较大的输出空间。默认每条回答分配 3000 个 token，回复被截断时自动增加配额并重试。在笔记本显卡（RTX 3070 Ti）上，9B 模型每条约 52 秒，4B 模型约 36 秒。

实测数据：9B 模型在摸底测试中 20 题全部正确，一个 4B 微调模型得分 17 题（恰好达到及格线）。详见 `reference/calibration.md`。

## 助手驱动模式

若本地模型运行于可执行命令行的 AI 工具中，可将本文件夹作为技能安装，然后要求其执行自检。助手按照 `SKILL.md` 的流程操作：检测平台、询问是否进行摸底测试、扫描配置、判断带日期的语句、生成报告。

## 安装

将本仓库克隆或复制到 AI 助手的技能目录中（`git clone https://github.com/40n14/agent-selfcheck-basic ~/.claude/skills/agent-selfcheck-basic`），例如 `~/.claude/skills/agent-selfcheck-basic/`、`~/.codex/skills/`、`~/.dsh/skills/` 或 `~/.agents/skills/`。也可放置于任意位置，直接使用上述 `run --api` 命令。需要 Python 3.8 或更高版本，无需安装额外依赖。

## 隐私

所有处理均在本机完成。脚本仅读取 `scripts/profiles.json` 中列出的文件及用户自行添加的目录；路径名中含有 `secrets`、`private`、`diary`、`.env`、`sessions`、「私人」、「日记」等字样的一律跳过；写入仅限 `~/.agent-selfcheck`（或通过 `--out` 指定的目录）。疑似密钥或密码的内容不会被发送给模型。

## 许可

MIT，见 `LICENSE`。
