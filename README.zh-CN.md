# agent-selfcheck-basic（基础版）

[English](README.md)

给 AI 助手做只读自检，专门为**本机小模型**准备。它查这台电脑上各家 AI（Claude Code、Codex、Gemini CLI、Cursor、OpenCode、Windsurf、DeepSeek Harness，以及共用的 `~/.agents`）的说明文件、记忆、技能、定时任务和配置，写一份报告，什么都不改。

这是 [agent-selfcheck](https://github.com/40n14/agent-selfcheck) 的基础版，两版用的是同一个脚本，区别只在说明：基础版的说明短（约 3 KB，完整版 11 KB），上下文小的模型也装得下；做的事也只到小模型能稳定做好的那一步。

| | 基础版 | 完整版 |
|---|---|---|
| 脚本自己的检查：坏路径、索引缺漏、重复、过大的文件、残留 | 有 | 有 |
| 模型判断带旧日期的句子（每句答一个词） | 有 | 有 |
| 模型通读全部文件、跨文件比对 | 没有 | 有 |
| 在副本上准备修改，交人审核 | 没有 | 有 |

## 省事的用法：脚本带着模型跑

先把模型挂在本机的 OpenAI 风格接口上，然后跑一条命令：

```
python scripts/selfcheck.py run --api http://127.0.0.1:5001/v1 --model "<模型名>" --lang zh
```

Windows 上把 `python` 换成 `py`。脚本扫描你的配置，把每一句带旧日期的话单独拿去问模型（只答一个词），最后写出 `report.md`。模型只看得到这些句子。

这个技能用 DeepSeek flash 1017 校准。小模型的判断可能没那么靠得住，想先测一下就加 `--probe`：用 20 句样例做一轮摸底（小模型上大约 10 到 20 分钟）。摸底是可选的，默认不做；结果按 `--model` 的名字记下，90 天内再跑会直接用。不做摸底时，模型的回答照样采用，报告里会注明没测过。

常见地址：

| 服务 | 地址 |
|---|---|
| KoboldCpp | `http://127.0.0.1:5001/v1` |
| llama.cpp server | `http://127.0.0.1:8080/v1` |
| Ollama | `http://127.0.0.1:11434/v1` |
| LM Studio | `http://127.0.0.1:1234/v1` |

- 地址必须在本机，因为你笔记里的句子会发过去。要用别的机器，自己加 `--allow-remote`。
- 接口要钥匙的话，把钥匙放进环境变量，传变量的**名字**：`--api-key-env MY_KEY_VAR`。
- 会「先想再答」的模型要留够余地：默认每句给 3000 个 token，被截断时自动加量重试。笔记本显卡（RTX 3070 Ti）上 9B 模型一句约 52 秒，4B 约 36 秒。

实测：9B 模型摸底 20 句全对，一个 4B 微调模型 17 句（正好是及格线）。见 `reference/calibration.md`。

## 另一种用法：模型自己跑命令

如果你的本地模型跑在一个能执行命令的 AI 工具里，把这个文件夹当技能装上，跟它说「做一次自检」。它会照 `SKILL.md` 走：查平台、问你要不要摸底、扫描、判断带日期的句子、出报告。

## 安装

把这个仓库克隆或复制到你那个 AI 的技能目录（`git clone https://github.com/40n14/agent-selfcheck-basic ~/.claude/skills/agent-selfcheck-basic`），比如 `~/.claude/skills/agent-selfcheck-basic/`、`~/.codex/skills/`、`~/.dsh/skills/` 或 `~/.agents/skills/`。也可以放在任何地方，直接用上面的 `run --api`。需要 Python 3.8 以上，不用装别的东西。

## 隐私

全部在本机跑。脚本只读 `scripts/profiles.json` 里列的文件和你自己加的文件夹；名字里带 `secrets`、`private`、`diary`、`.env`、`sessions`、「私人」「日记」这类的一律不打开；只往 `~/.agent-selfcheck`（或你用 `--out` 指定的文件夹）里写东西。像钥匙或密码的句子不会拿给模型看。

## 许可

MIT，见 `LICENSE`。
