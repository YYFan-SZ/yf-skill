# yf-skill

我的 Codex Skill 集合，按“一个 Skill 一个文件夹”的方式维护。

## 已收录 Skill

| Skill | 用途 | 适合场景 |
|---|---|---|
| [`xhs-search-traffic-framework`](./xhs-search-traffic-framework/) | 小红书搜索流量方案、关键词布局、内容矩阵和笔记文案 | 搜索流量规划、SEO文案、内容矩阵 |
| [`xhs-batch-publisher`](./xhs-batch-publisher/) | 批量整理资料并制作小红书图文笔记发布包 | 批量制作图文笔记、封面、内容页和发布文案 |

后续会继续收录可复用的通用 Skill，并逐步扩展批量发布器对不同资料类型的支持。

## 目录规则

每个一级文件夹都是一个独立 Skill，至少包含：

```text
skill-name/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

Skill需要单独使用时，只复制对应的 Skill 文件夹，不需要安装整个仓库。

## 单独安装某个 Skill

将目标文件夹复制到本机 Codex Skill 目录，例如：

```text
C:\Users\你的用户名\.codex\skills\xhs-search-traffic-framework\
```

也可以将整个仓库放在自定义 Skill 目录中，再按本机 Codex 配置建立路径入口。

## 使用边界

- 每个 Skill 的具体能力和限制，以对应目录下的 `SKILL.md` 为准
- 仓库不保存账号密码、Cookie、Token、授权二维码或业务数据
- 涉及飞书、小红书或其他外部平台的操作，需要用户明确授权
- 本仓库中的策略和文案不承诺平台排名或固定流量结果

## 合作联系

如需定制 Skill、内容工作流或批量制作方案，可联系微信：`zhengyyff123`
