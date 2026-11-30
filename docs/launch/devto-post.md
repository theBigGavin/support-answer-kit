# dev.to — 发布稿（可直接复制提交 / API 可发布）

**Title：**
The 20 buyer questions every indie SaaS dev keeps answering — with copy-paste replies

**Tags：** productivity, saas, opensource, customer支持 注意：dev.to 标签须英文，实际提交用：`productivity`, `saas`, `opensource`

**Body（markdown，可直接粘贴）：**

Two years of customer support for our own products taught us one thing: 80% of buyer questions are the same 20 questions. Trial conversion, pricing objections, "can I trust you", refunds, churn signals.

We desensitized 20 real buyer Q&A pairs and turned each into a copy-paste reply template — each card includes a one-line context note so you know *when* to use it.

- Repo: https://github.com/theBigGavin/support-answer-kit
- Cards file: https://github.com/theBigGavin/support-answer-kit/blob/main/cards/qa-cards.md
- License: MIT (open source beta, free during beta; hosted version in the works — not promised to stay free forever)

What question do *you* answer the most? We might add it to the next batch.

**API 发布方式（0 元，凭证存本地环境变量 DEVTO_API_KEY，不外泄）：**
```
curl -s -X POST https://dev.to/api/articles -H "api-key: $DEVTO_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"title":"<上面的 Title>","tags":["productivity","saas","opensource"],"body_markdown":"<上面的 Body>"}'
```
**发布后登记：** 在 issue #1 评论区补 `dev.to | <文章链接> | <时间>`，并贴 `curl https://dev.to/api/articles?username=theBigGavin` 匿名 JSON。
