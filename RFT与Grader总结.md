# RFT 与 Grader 总结

## 一、RFT 是什么

**RFT（Reinforced Fine-Tuning）** = 用强化学习的思路（对 Agent/模型输出打分，基于打分迭代训练）+ 微调的技术手段。

- **RLHF**：依赖**人工偏好标注** + 训练 **Reward Model**，把人类反馈转化为 Reward 信号。
- **RFT**：依赖 **Grader** 自动分配 Reward 信号，无需人工标注偏好。

**流程简述**：Training Dataset → LLM Model → Output → **Grader 打分 (0–1)** → Score 作为 Reward 信号 → 更新模型参数、最大化 Reward → 循环。

因此 RFT 通常只需**几十条**数据即可见效：模型学的是「产生能拿高分的输出」的**模式/策略**，而不是背答案，泛化更好。

**优势**：
- 数据准备快：不需要人工标注偏好对 (A vs B)。
- 效率高：目标单一（最大化 Grader 分数），模型自动在参数空间里找最优策略。

---

## 二、Grader 是什么

在 RFT 里，**Grader** 就是一个**自动打分器**：

- **输入**：模型的 **Response** + 标准 **Reference**（有时还有 prompt/题目）。
- **输出**：**0–1 的分数**，直接作为强化学习中的 **Reward**。

它不学「人类偏好分布」，只做一件事：**对「Response 相对 Reference 有多好」给出可计算的标量**，从而替代 RLHF 里「人标 + Reward Model」的那一套。

---

## 三、Grader 的常见实现方式

| 方式 | 做法 | 适用场景 |
|------|------|----------|
| **规则/指标** | 编辑距离、BLEU/ROUGE、精确匹配、正则等，归一化到 [0,1] | 格式固定、关键词/模板、摘要、短答案 |
| **语义相似度** | 用 sentence embedding 算 Response 与 Reference 的相似度再映射到 [0,1] | 开放问答、释义、意图匹配 |
| **LLM-as-Judge** | 用另一个 LLM，根据 Reference 对 Response 打分，prompt 中约定 0–1 与格式 | 开放性、推理、多步任务，规则难写时 |
| **可训练小模型** | 训练一个「Response vs Reference → 分数」的模型，标签来自规则或少量人工 0–1 | 需要与业务强一致、又希望可学习时 |

实现时注意：分数范围固定到 [0,1]、Grader 尽量稳定一致、Reference 质量会直接影响模型学到的目标。

---

## 四、RFT 的 Grader 与 RLHF 的 Reward Model：是一回事吗？

**抽象层面**：都是「输入 (上下文, 回复) → 输出标量分数」的 Reward 函数，给 RL/策略梯度用。从角色上说，可以都叫 Reward Model。

**具体层面**：训练目标、数据形式和分数含义不同，不能混为一谈。

| 维度 | RLHF 的 Reward Model | RFT 的 Grader（若做成可训练 RM） |
|------|----------------------|----------------------------------|
| **输入** | (prompt, response) 或 (prompt, A, B) 比较 | (prompt, **reference**, response)，打分时已知 reference |
| **学的目标** | 「人更偏好哪一个」 | 「response 相对 reference 有多好」 |
| **训练标签** | 人做 **A vs B 二选一**，需要大量多样偏好对 | **(response, reference, 分数)**，分数可来自规则或少量人工 |
| **学的本质** | 人类偏好的复杂分布 | 相对 reference 的匹配/正确度，目标更单一 |

因此：
- **RLHF**：学「人喜欢哪种回答」→ 偏好多维、主观，需要**大量**偏好对。
- **RFT**：学「response 相对 reference 能打几分」→ 目标简单、可形式化，**数据量可以少很多**。

**结论**：接口上都是 Reward Model；但**训练目标、数据形式和分数含义不同**，不能当成同一种 RM 直接互换使用。

---

## 五、一句话对照

- **RLHF**：用「人」定义好与坏，用 Reward Model 把偏好变成 Reward，数据贵、需求大。
- **RFT**：用「Grader（Response vs Reference）」定义好与坏，Score 即 Reward，数据便宜、目标清晰、少量数据即可训练。

---

*文档由 RFT/Grader 讨论整理而成，便于后续查阅与分享。*
