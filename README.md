# job-audit 岗位分析、定制简历与简历审计

`job-audit` 是面向求职者的 Codex Skill，原名 `job-application`。它可以审计已有简历，也可以从岗位描述（JD）提取任务、能力和工具要求，再根据本人真实经历起草定制简历。

## 安装

将仓库克隆到 Codex 的技能目录，目标文件夹使用新名称 `job-audit`。

```sh
git clone https://github.com/zherutang-oss/job-application.git "${CODEX_HOME:-$HOME/.codex}/skills/job-audit"
```

通过 Git 安装过旧版时，将旧目录重命名为 `job-audit`，在该目录运行 `git pull --ff-only`，随后用 `$job-audit` 调用。手动安装的用户可下载新版文件，放到改名后的技能目录。

## 使用

### 审计已有简历

> 用 $job-audit 审计这份简历。指出哪些职责可能写夸了，哪些任职或业绩数据需要核对，并给出处理建议。

只提供简历就能开始。报告逐条列出原句、依据、处理优先级和追问。有目标 JD 时可一起检查岗位匹配。公司主体或业务会影响判断时，使用必要的公开公司线索查询。单独审计默认只读。详见 [简历审计规则](references/resume-audit.md)。

### 按岗位定制简历

> 用 $job-audit 分析这份 JD 和我的简历。先列重点岗位要求与对应经历，再用已确认的事实给我一版定制简历。

只有 JD 时，先给出岗位分析和需要补充的经历清单。匹配时区分直接证据、可迁移证据、待核实事项和明确缺口。按需要可交付 ATS 纯文本、BOSS 在线字段或面试追问清单。单独安装即可使用；同时有 `resume-builder` 时可直接接续它的写作规则。

## 来源

岗位分析改编自 [hr-job-analysis](https://github.com/zherutang-oss/hr-job-analysis)，简历写作改编自 [resume-builder](https://github.com/zherutang-oss/resume-builder)。上游原作者为 `zherutang-oss`，原版权声明和 MIT 许可见 [上游许可](references/UPSTREAM-LICENSE)。
