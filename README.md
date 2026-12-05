# dou-tone

<!-- techdou-show:begin -->

[English](README.en.md)

![dou-tone 项目配图](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

按豆哥文风审阅、润色或改写中文及中英混排正文。适合论文、讲义、报告、技术说明和 PPT 文案，也可把已有材料整理成稿。保留原稿的术语、事实、引用、论证和必要限定。[完整执行规则](SKILL.md)

## 安装与更新

仓库根目录就是技能目录。按宿主选择一个安装位置，避免加载同名副本。下例使用当前公开仓库地址。维护来源见 [NOTICE.md](NOTICE.md)。

```bash
# 多宿主共享路径
git clone https://github.com/techdou-cli/dou-tone.git ~/.agents/skills/dou-tone

# 或安装到 Claude Code 路径
git clone https://github.com/techdou-cli/dou-tone.git ~/.claude/skills/dou-tone
```

已有 Git 检出先保存本地改动，再运行 `git pull --ff-only`。分支已经分叉时，处理合并并保留本地修改。ChatGPT 用户通过其技能管理入口安装。

## 使用

```text
使用 $dou-tone 按 L2 润色这段论文，保留术语、数值、全部引用和必要限定。
使用 $dou-tone 把这些知识点整理成学生可独立阅读的讲义，不增加实验事实。
使用 $dou-tone 审阅这份讲义的文风，只给建议，不修改文件。
使用 $dou-tone 分别整理讲义正文和一页 PPT 文案，按各自用途表达。
```

| 级别 | 可调整的范围 |
| --- | --- |
| L1 校对 | 错别字、标点、明显语病和格式 |
| L2 润色 | 措辞、句式和衔接，保留结构和观点 |
| L3 深度润色 | 调整局部句序和段落，保留核心结论 |
| L4 重写 | 重组已有内容，保留事实和核心意思 |
| L5 成稿 | 根据已有材料组织成稿，明示拟例 |

“润色”默认 L2。用户指定的范围、限制和用途优先。只审阅时给出有原文依据的建议，写回须有明确请求。纯概念问答、检索解读、研究设计、事实核验、代码修改、忠实翻译、信息提取和仅排版转格式由对应流程负责。混合任务中本技能处理写作，DOCX、PDF、PPTX 的制作由宿主文件能力负责。

## 学术与讲义规则

学术材料保留概念、公式、引用、实验条件及主张强度。涉及显著性、因果或创新的判断沿用已有证据。讲义正文以学生能够独立阅读为目标，用连贯自然段解释概念和机制。可改写的讲义正文避用破折号、冒号领起和标签式段首。代码、公式、原文引语和固定格式按原样保留。

按实际关系组织句段，按意义拆解多层条件与长定语。原理说明、实验步骤和幻灯片页面按各自用途写，必要步骤保留编号。段落长度、句数和列表数量服从内容。

| 用途 | 参考 |
| --- | --- |
| 论文、开题、科研汇报 | [学术写作](references/academic-writing.md) |
| 学生讲义、教材、教程正文 | [学生讲义](references/handout-writing.md) |
| 教案、说课、教师活动 | [教学写作](references/teaching-writing.md) |
| PPT 标题、页面与配套文字 | [PPT 文案](references/ppt-writing.md) |
| 报告、方案与申请 | [报告写作](references/report-writing.md) |
| 技术方案、需求与部署说明 | [项目写作](references/project-writing.md) |
| 日常短说明 | [日常写作](references/daily-writing.md) |
| 博客、公众号和个人介绍 | [个人写作](references/personal-writing.md) |
| 作者声音校准与模板化表达 | [Humanizer 编辑经验](references/humanizer-lessons.md) |
| 已定位的具体表达问题 | [Humanizer 模式参考](references/humanizer-patterns.md) |
| 整章或反复修改后的终审 | [长文复查](references/long-doc-sweep.md) |

按交付物选一个主参考，必要时补一份辅助参考。与专业或文件技能协作时，共用一次写作流程和一份成稿。

## 可选检查

从仓库根目录运行以下命令。在其他目录运行时使用脚本与输入的绝对路径。文本检查器需要 Python 3，输入为 UTF-8 纯文本或 Markdown。

```bash
python3 scripts/dou_lint.py --self-test
python3 scripts/dou_lint.py --profile handout draft.md
python3 scripts/dou_lint.py --profile academic --json draft.md
python3 evals/check_routing.py --self-test
```

`STYLE` 提示候选的讲义表达问题，`REVIEW` 提供需要结合语境的线索。退出码 0 表示未命中所选失败条件，1 表示命中 `STYLE` 或启用 `--fail-on-warn` 后命中 `REVIEW`，2 表示读取错误。脚本只提供只读检查，事实和最终文风仍需人工核对。DOCX 或 PDF 需先取得供检查的文本。

## 验证与维护

[路由检查说明](evals/matching.md)区分元数据匹配和实际工作流。[routing.json](evals/routing.json)包含 24 条正向、间接、反向、混合和维护请求，[writing.md](evals/writing.md)提供写作场景。独立评估时只给执行者请求和必要元数据，保留预期答案供之后比较。

```bash
python3 evals/check_routing.py decisions.json
```

该命令比较已有判断的标签完整性和一致性。真实宿主的调用和交付流程需另行复核。CI 检查技能格式、Python 编译、文本检查器和路由比较器自检。

本仓库为 [techdou/dou-tone](https://github.com/techdou/dou-tone) 的 fork。[NOTICE.md](NOTICE.md)记录的维护地址为 [douxl-lab/dou-tone](https://github.com/douxl-lab/dou-tone)。项目源于 [oil-oil/oil-tone](https://github.com/oil-oil/oil-tone)，保留 Humanizer 参考并独立维护学术、讲义与 Agent 调用规则。MIT 许可、版权声明与引用版本见 [LICENSE](LICENSE) 和 [NOTICE.md](NOTICE.md)。
