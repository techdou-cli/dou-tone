# dou-tone

<!-- techdou-show:begin -->

[简体中文](README.md)

![dou-tone project illustration](.github/readme/techdou-show.webp)

<!-- techdou-show:end -->

Review, polish, or rewrite Chinese and mixed Chinese–English prose in the author's established style. Use it for papers, teaching materials, reports, technical documents, and slide copy. It preserves the terminology, facts, citations, argument, and qualifications in the source. [Full skill instructions](SKILL.md)

## Installation and updates

The repository root is the skill directory. Choose one location supported by your host to avoid duplicate copies. The examples use the current public repository address.

```bash
# Shared skill directory for compatible hosts
git clone https://github.com/techdou-cli/dou-tone.git ~/.agents/skills/dou-tone

# Or install into the Claude Code skill directory
git clone https://github.com/techdou-cli/dou-tone.git ~/.claude/skills/dou-tone
```

Save local changes before running `git pull --ff-only` in an existing checkout. If the branches have diverged, resolve the merge while preserving your edits. For ChatGPT, use its skill management interface.

## Usage

```text
Use $dou-tone at L2 to polish this paragraph while keeping all terms, numbers, citations, and qualifications.
Turn these notes into a handout that students can read on their own. Do not add experimental claims.
Review the writing in this handout and give suggestions without editing the file.
Draft the handout text and one slide separately so each fits its purpose.
```

| Level | Editing scope |
| --- | --- |
| L1 Proofread | Correct typos, punctuation, clear language errors, and formatting |
| L2 Polish | Improve wording and flow while preserving structure and claims |
| L3 Substantive edit | Reorder sentences or paragraphs locally and preserve key conclusions |
| L4 Rewrite | Reorganize existing material and retain the facts and meaning |
| L5 Draft from source | Organize supplied material and label invented examples as such |

Polishing defaults to L2. Use the level and scope the user specifies. Review-only requests return source-grounded feedback. Editing a file requires a request to do so. Use dedicated workflows for research, factual verification, code changes, faithful translation, extraction, layout, and format conversion. In mixed tasks, this skill handles the prose and the host's file tools handle DOCX, PDF, and PPTX output.

## Academic and teaching material

Preserve concepts, equations, citations, experimental conditions, and the strength of each claim. Keep statements about significance, causality, and novelty within the existing evidence. Write student handouts as connected prose that students can follow on their own. In editable Chinese handout text, avoid dash asides, colon-led explanations, and section labels used as sentence openings. Preserve code, formulas, quotations, and fixed formats.

Group related ideas, unpack stacked conditions, and keep procedural numbering when it helps. Write conceptual explanations, experimental instructions, and slides for their respective uses. Let the content determine sentence, paragraph, and list length.

| Use case | Reference |
| --- | --- |
| Papers, proposals, research presentations | [Academic writing](references/academic-writing.md) |
| Student handouts, textbooks, tutorials | [Handout writing](references/handout-writing.md) |
| Lesson plans and teacher activities | [Teaching writing](references/teaching-writing.md) |
| Slide titles, content, and speaker copy | [Slide writing](references/ppt-writing.md) |
| Reports, proposals, and applications | [Report writing](references/report-writing.md) |
| Technical plans, requirements, and deployment notes | [Project writing](references/project-writing.md) |
| Short everyday explanations | [Everyday writing](references/daily-writing.md) |
| Blogs, public posts, and personal bios | [Personal writing](references/personal-writing.md) |
| Author voice and formulaic wording | [Humanizer editing lessons](references/humanizer-lessons.md) |
| Specific expression patterns | [Humanizer patterns](references/humanizer-patterns.md) |
| Final review of a chapter or heavily revised draft | [Long-document review](references/long-doc-sweep.md) |

Start with one reference for the deliverable, adding a second only when relevant. When a domain or file skill is involved, share one writing pass and one final draft.

## Optional checks

Run the commands from the repository root, or use absolute script and input paths. The text checker takes UTF-8 Markdown or plain text and uses Python 3.

```bash
python3 scripts/dou_lint.py --self-test
python3 scripts/dou_lint.py --profile handout draft.md
python3 scripts/dou_lint.py --profile academic --json draft.md
python3 evals/check_routing.py --self-test
```

`STYLE` flags possible handout-style issues. `REVIEW` flags wording that needs context. Exit code 0 means none of the selected failure conditions matched. Exit code 1 means `STYLE` matched, or `REVIEW` matched with `--fail-on-warn` enabled. Exit code 2 means a read error. The checker is read-only and leaves factual and editorial judgments to the reviewer. Provide extracted text for DOCX or PDF input.

## Evaluation and maintenance

The [routing guide](evals/matching.md) distinguishes metadata matching from actual workflow execution. [routing.json](evals/routing.json) contains 24 positive, indirect, negative, mixed, and maintenance requests. [writing.md](evals/writing.md) provides writing scenarios. Give independent evaluators the request and essential metadata, then compare their decisions with the expected answers.

```bash
python3 evals/check_routing.py decisions.json
```

The comparator checks label completeness and agreement. Verify real invocation and execution separately in the target host. CI covers the skill format, Python compilation, and self-tests for the text checker and routing comparator.

This repository is a fork of [techdou/dou-tone](https://github.com/techdou/dou-tone). The [provenance notice](NOTICE.md) records [douxl-lab/dou-tone](https://github.com/douxl-lab/dou-tone) as the maintenance repository. The project began as a derivative of [oil-oil/oil-tone](https://github.com/oil-oil/oil-tone), retains the Humanizer references, and independently maintains its academic, handout, and agent-routing rules. See the [MIT license](LICENSE) and [provenance notice](NOTICE.md).
