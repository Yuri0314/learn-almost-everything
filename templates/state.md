---
topic: <学习主题>
mode: grounded            # grounded | open-research | concept
level: 新手               # 新手 | 有底子（两档软指引，非状态机）
source_scope: []          # grounded: repo/文件/符号; open-research: url 列表
staleness_anchor:         # 仅 grounded 需要；用于跨会话检测材料是否变化
  type: git_commit        # git_commit | mtime
  value: ""               # commit hash 或 路径+mtime
  on_change: 重读受影响文件，并把相关节点标 ⚠️待复核
anchors: []               # 用户已知、可用来搭桥的旧知识
current_node: ""          # 当前学到哪个节点
stuck_count: 0            # 同一点连错计数；==2 → 降台阶给答案，给完转回小输出
last_session: ""          # YYYY-MM-DD
next_review: ""           # YYYY-MM-DD；开局先复习 next_review 已到期的节点
---

## 骨架（全局地图）
<!-- 开局先画：核心心智模型 / 关键争议 / 方法论。可用 Mermaid 思维导图。 -->
<!-- 后续每个循环把细节挂到这张图上。 -->

## 已掌握 ✅
<!-- 格式：- [✅] <节点> | 我的话: <用户自己的复述> | 来源: <file:symbol 或 url> | 置信: ✅有据/⚠️推断/❓争议 -->

## 盲区 · 待补 🔲
<!-- 格式：- [ ] <节点> | next_review: YYYY-MM-DD | box: 1 | 来源: <...> -->
<!-- SRS 固定 Leitner 档：box1→+1d, box2→+3d, box3→+7d, box4→+16d；答对升一档，答错回 box1 -->

## 复习题 / 下次种子
<!-- 下次开局自测用的题 + 一行"下次从哪继续"的种子 -->

## <internal> scratchpad（每轮更新，内部用 —— 单一真值）
level= | stuck_count= | next=
<!-- scratchpad 是 level / stuck_count / next 的活值（single source of truth），每轮只更新这里。
     frontmatter 里的同名字段（level、stuck_count、next_review/current_node）在单元末/会话末同步一次即可，不在每轮重复维护。 -->

