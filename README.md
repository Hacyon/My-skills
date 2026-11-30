# slim-memory · 精简记忆 skill

给 AI 助手的长期记忆维护规矩：主记忆只留现行状态，细节按主题分流，删除必须经主人编号圈选，失效判定有据才判。

A skill for keeping an AI assistant's long-term memory slim and current: the main memory holds only current state, rules and an index; details live in topic files; deletions require the owner's numbered-list approval; and staleness is judged by hard/soft evidence signals, never by feel.

## 它解决什么

AI 助手的记忆只进不出，用久了必然出问题：旧说法当现行、办完的事还当待办、主文件越攒越厚以至于没人（和 AI）愿意读。本 skill 来自一套真实运行数月的记忆系统，给它立三条主规矩：

1. **主入口精简**：只留现行状态 + 规则 + 索引，细节按主题分文件，日志只作原始账。
2. **删除治理**：任何删除先列编号清单（保留 / 可删 / 已完成可删 / 需要确认），主人圈选后才删，删后回读验证。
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

> 请阅读这个 slim-memory skill，按它的架构与流程帮我维护长期记忆。删除任何记忆之前，先列编号清单等我圈选确认。

## 与 memory-curator 的关系

本 skill 的失效判断思路受 [Rick-newbit/memory-curator](https://github.com/Rick-newbit/memory-curator)（MIT）启发并改写；其余部分（精简架构、圈选制、作废直删、每周对账）为独立实践总结。两者主要分歧：本 skill 不设暂存流水账（学到即存对地方）、不按场景分类而按主题分文件、作废数据不打标留痕。

## License

MIT
