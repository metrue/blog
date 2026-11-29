---
title: 换到 Cursor 以后，工程师要做的事更多了
date: 2026-11-29T14:20:00.000Z
status: draft
---

最近因为各种原因，我们不得不从 Claude Code 和 Codex 全面转到 Cursor。

我关心的不是编辑器换了。换掉的是一整套搭配：模型，以及包着模型的 harness。Claude Code 带着它自己的 harness 和 Anthropic 的 frontier 模型，Codex 带着它自己的 harness 和 OpenAI 的 frontier 模型。这两套现在都用不了。Cursor 里我们能用的，是 Claude、Composer、GLM 和 Kimi，都不是原来那一档 frontier。

模型和 harness 一起换，日常工作一定会被影响。值得想清楚的是：到底什么在变，以及我们能做些什么，把这影响收小。

模型是大脑。它做 reasoning，想清楚，再告诉 harness 下一步做什么。用哪个模型，我们改不了。Frontier 不在可选范围里，大脑弱一分，就是现状。

Harness 不做思考。它做的是把思考变成结果的那些事。

它做 context engineering。送给模型的信息要正确，也要够，模型才能想全。各个 harness 自己的 system prompt 也算在这里面：那些 prompt 给输入加上基本约束，保证最低限度的正确性。

它做 tool orchestration。模型给出指令之后，挑选工具，调用工具，把判断做成动作。

它做 error handling。中间出了意外，还得让人交办的目标能继续走下去。

它还要决定 termination：用户要的这件事，是不是已经做完了。

模型是大脑。Harness 是把信息送进大脑、再把大脑的指令做成动作的那套协调。这个比喻不精确，分工是这个分工。一个 harness 在这几件事上都稳，模型的判断才到得了用户要的结果。

模型还是 frontier 的时候，很多粗糙会被模型自己补上，harness 也是配着那个模型长出来的。现在模型弱了，看漏上下文、工具用错、做到一半停住、出错不知道怎么收场，都会更常出现。我们对 harness 的依赖反而更重。

我们不是做 Cursor 的人。它的 system prompt 我们改不了，它怎么判断任务结束、出错之后怎么处理，我们也提不了要求。这些只能等 Cursor 团队自己改。

人还是能影响模型和 harness 之间的那一段。

交给它的需求可以更具体，更准确，更完整。约束写清楚。怎样算做完，写成可以执行的验收步骤。这些都会进到 context 里。模型看到的东西变了，它指给 harness 的下一步就会变。

所以，60 分的 harness，加上 60 分的模型，仍然可以做出以前要 frontier 模型和它原生 harness 才做得成的效果。前提是人给进去的信息有结构、完整、清楚。

人要做的事变多了。以前有一部分由模型和 harness 补上的判断，现在要自己补。

这次切换因此比换一个工具更大。它要求工程师真正理解自己的业务，理解自己的系统，并且把这份理解写成一套能指导 AI 的任务。指导的对象是 harness 和 model 加在一起：目标是什么，边界在哪里，做到哪一步才算完。

人把这三件事说清楚，弱一档的模型和一个改不了的 harness，才有机会做成以前要 frontier 才做得成的事。
