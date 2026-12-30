# slim-memory · 精简记忆 skill

给 AI 助手的长期记忆维护规矩：主记忆只留现行状态，细节按主题分流，删除必须经主人编号圈选【已作废 2026-12-30：改为备份后直删并汇报】，失效判定有据才判。

A skill for keeping an AI assistant's long-term memory slim and current: the main memory holds only current state, rules and an index; details live in topic files; deletions are made directly after a verified full backup and reported afterwards (the former numbered-list approval gate was abolished on 2026-12-30); and staleness is judged by hard/soft evidence signals, never by feel.

## Introduction

**slim-memory** is a long-term memory maintenance skill for AI assistants, distilled from a memory system that has been running in daily use for months — not designed on paper, but fixed, rule by rule, every time real memory went wrong.

AI memory only ever grows. Left alone, it fills with superseded facts stated as current, finished tasks still listed as pending, and a main file too bloated for anyone — human or AI — to actually read. slim-memory attacks all three failure modes. The main memory holds only current state, standing rules, and an index; everything else is filed by topic, and daily logs are treated as raw records, never as current truth. New facts are written straight to where they belong — there is no staging inbox, because a staging inbox is where bloat starts.

Deletion is governed, not improvised. Items proposed for deletion are first classified — keep / deletable / completed / needs confirmation — then, after a verified full backup, deletable items are deleted directly and reported afterwards; no owner circling or per-item approval is required (numbered-list approval gate abolished 2026-12-30). Staleness is judged by evidence, not vibes: hard signals (an expiry date passed, the owner changed their mind, a newer sourced fact, a method proven not to work) are acted on immediately, soft signals (not mentioned in a while, "feels old") only ever reach a to-verify list. One deliberate exception: values formally retracted by their source are deleted outright, note and all — leaving them in place is how they get used again by accident.

A weekly cleanup ties it together, with before-and-after counts reconciled so every change can be explained. The result is a memory that stays small enough to read, current enough to trust, and safe enough to maintain automatically.

## 它解决什么

AI 助手的记忆只进不出，用久了必然出问题：旧说法当现行、办完的事还当待办、主文件越攒越厚以至于没人（和 AI）愿意读。本 skill 来自一套真实运行数月的记忆系统，给它立三条主规矩：

1. **主入口精简**：只留现行状态 + 规则 + 索引，细节按主题分文件，日志只作原始账。
2. **删除治理**【已作废 2026-12-30】：旧版为编号清单圈选；现行版备份后直接删、回读验证、只汇报改了什么。
3. **失效有据**：硬信号才当场处置，软信号只进待核清单；清理前后条目数对账。

另有一条例外：被数据源正式作废的旧数值直接删、不留痕——留着就是下次误用的种子。

## 文件结构

```
slim-memory/
├── SKILL.md                  # 正文：架构、写入规矩、删除治理、定期清理流程
└── references/
    └── 失效判断逻辑.md        # 附件：硬/软信号表、冲突判定、A/B/C 分档
```

两个文件是一套，附件不要漏。

## 怎么用

**方法一（支持 skill 的环境）**：把整个文件夹放进你的 AI 的 skills 目录，然后对它说「整理记忆」或「清理一下记忆」即可触发。

**方法二（任意 AI）**：把 `SKILL.md` 和 `references/失效判断逻辑.md` 一起发给你的 AI，并对它说：

> 请阅读这个 slim-memory skill，按它的架构与流程帮我维护长期记忆。删除记忆前先整份备份，删后回读验证并汇报改了什么（2026-12-30 新原则，圈选制已作废）。

## 与 memory-curator 的关系

本 skill 的失效判断思路受 [Rick-newbit/memory-curator](https://github.com/Rick-newbit/memory-curator)（MIT）启发并改写；其余部分（精简架构、圈选制【已作废 2026-12-30】、作废直删、每周对账）为独立实践总结。两者主要分歧：本 skill 不设暂存流水账（学到即存对地方）、不按场景分类而按主题分文件、作废数据不打标留痕。

## License

MIT
