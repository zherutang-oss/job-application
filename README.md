# job-application 求职分析、真实性审计与工作模拟

`job-application` 是面向求职者的 Agent Skill。它可以拆解岗位描述（JD），结合目标公司的业务近况和招聘缘由匹配真实经历、起草定制简历，也可以审计原始经历与简历，或模拟岗位日常工作。

## 安装

### Codex

将仓库克隆到 Codex 的技能目录，目标文件夹使用 `job-application`。

```sh
git clone https://github.com/zherutang-oss/job-application.git "${CODEX_HOME:-$HOME/.codex}/skills/job-application"
```

已通过 Git 安装的用户可以在技能目录运行 `git pull --ff-only`。如果之前安装到了 `job-audit` 目录，请将目录名改回 `job-application` 后更新。手动安装的用户可将新版文件放入 `job-application` 目录。

### WorkBuddy

下载 [仓库 ZIP](https://github.com/zherutang-oss/job-application/archive/refs/heads/main.zip)，解压后找到直接包含 `SKILL.md` 和 `references/` 的文件夹。在 WorkBuddy 打开「技能 → 添加技能 → 上传技能」，导入该文件夹或将其完整压缩后导入。安装后新开任务，请 WorkBuddy 使用 `job-application` 分析一份 JD 或模拟岗位工作。公司调研依赖 WorkBuddy 当前可用的公开信息检索和网页访问能力。 [腾讯云技能导入说明](https://main.qcloudimg.com/raw/document/product/pdf/862_129183_cn.pdf#page=5)

## 使用

### 公司调研与岗位拆解

> 用 job-application 分析这份 JD，公司是〔公司名〕。查这个岗位会做什么、相关业务近况，以及为什么现在招人。

定位岗位所属业务线，核对与岗位相关的公开变化和招聘线索。岗位摘要区分 JD 明示、公开证据、合理推断和待核实事项。

### job-audit 真实性审计

> 用 $job-application 的 job-audit 子流程审计这份简历。指出哪些职责可能写夸了，哪些任职或业绩数据需要核对，并给出处理建议。

- **原始经历审计**。从口述、笔记或项目记录出发，核对实际分工、交付物、数字和成果归属，交经历事实清单。
- **简历审计**。从成稿逐条回查原始经历和证据，列出原句、问题、依据及处理建议。有目标 JD 时可一起检查岗位匹配。

两种审计都先核对经历对应的公司与当时的岗位，再从工作流程反向追问。仅凭本人陈述的事项标为「本人陈述，待佐证」。详见 [job-audit 审计规则](references/resume-audit.md)。

### 按岗位定制简历

> 用 $job-application 分析这份 JD 和我的简历。先列重点岗位要求与对应经历，再用已确认的事实给我一版定制简历。

只有 JD 时，先给出岗位分析和需要补充的经历清单。匹配时区分直接证据、可迁移证据、待核实事项和明确缺口。按需要可交付 ATS 纯文本、BOSS 在线字段或面试追问清单。单独安装即可使用；同时有 `resume-builder` 时可直接接续它的写作规则。

### 模拟岗位工作

> 用 job-application 模拟这份工作。先展示一个典型工作日，再带我完成一个高频任务，最后复盘交付物。

也可以要求直接演示完整过程和示例交付物。典型工作日区分 JD 或公开资料支持的职责和模拟假设。详见 [岗位工作模拟规则](references/job-simulation.md)。

## 来源

岗位分析改编自 [hr-job-analysis](https://github.com/zherutang-oss/hr-job-analysis)，简历写作改编自 [resume-builder](https://github.com/zherutang-oss/resume-builder)。上游原作者为 `zherutang-oss`，原版权声明和 MIT 许可见 [上游许可](references/UPSTREAM-LICENSE)。
