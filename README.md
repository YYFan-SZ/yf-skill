# yf-skill

我的 Codex Skill 集合。这个仓库采用“一仓库、多 Skill”的方式维护：每个一级文件夹都是一个可以单独安装和使用的 Skill，不需要为了使用其中一个而安装全部内容。

## 为什么做这个仓库

很多重复工作并不是一次性问答，而是有固定的输入、判断顺序、输出格式和检查规则。Skill的作用就是把这些经验固化下来，让同类任务可以重复执行、持续迭代，也方便之后分享给合作伙伴或客户。

当前仓库主要围绕两类工作：

1. 小红书搜索流量和 SEO 文字方案
2. 小红书图文笔记的批量制作、排版和发布包整理

## 已收录 Skill

| Skill | 解决什么问题 | 典型输入 | 主要输出 |
|---|---|---|---|
| [`yf-xhs-search-traffic-framework`](./yf-xhs-search-traffic-framework/) | 把产品或主题拆成搜索关键词、内容矩阵和可用文案 | 产品、目标人群、场景、核心词、已有笔记 | 关键词库、9位埋词、内容矩阵、标题正文、互动承接文案 |
| [`yf-xhs-batch-publisher`](./yf-xhs-batch-publisher/) | 把一批资料整理成小红书图文笔记发布包 | Word/PDF/图片资料、地区、学科、发布范围、视觉要求 | 封面、内容页、目录页、标题、正文、标签和发布字段 |

## 选择哪个 Skill

### 需要做搜索流量方案时

使用 `yf-xhs-search-traffic-framework`，例如：

```text
帮我围绕通勤包做小红书搜索流量方案
帮我围绕这个产品生成7篇内容矩阵
帮我写一篇带标题、封面和评论区文案的小红书笔记
```

### 需要批量制作图文笔记时

使用 `yf-xhs-batch-publisher`，例如：

```text
把这个资料文件夹批量制作成小红书图文笔记
把原卷版和解析版整理成封面、内容页和目录页
按发布者 B 的模板制作并写入飞书 Base
```

这个 Skill 当前内置的成熟流程主要来自中高考真题资料制作，但文件夹名称已经抽象为通用的批量发布器。后续可以在保持仓库结构不变的情况下，继续增加教师资料、课程资料、产品资料等输入类型。

## 每个 Skill 的目录结构

```text
yf-skill/
├── README.md
├── .gitignore
├── yf-xhs-search-traffic-framework/
│   ├── SKILL.md
│   ├── README.md
│   ├── agents/
│   │   └── openai.yaml
│   └── references/
└── yf-xhs-batch-publisher/
    ├── SKILL.md
    ├── README.md
    └── agents/
        └── openai.yaml
```

`SKILL.md` 是 Codex真正读取的核心规则；Skill目录下的 `README.md` 面向人类，用来解释背景、输入、流程和限制；`agents/openai.yaml` 用于 Skill 在界面中的名称和默认提示词。

## 单独安装某个 Skill

1. 打开仓库中对应的一级文件夹
2. 将整个文件夹复制到自己的 Codex Skill 目录
3. 保留该文件夹内的 `SKILL.md`、`agents` 和 `references` 等资源
4. 重新打开 Codex或刷新 Skill列表

例如安装搜索流量 Skill：

```text
复制 yf-xhs-search-traffic-framework/
到 C:\Users\你的用户名\.codex\skills\yf-xhs-search-traffic-framework\
```

只安装一个 Skill 时，不需要复制另一个文件夹。

## 使用边界

- 每个 Skill 的具体能力以对应目录下的 `SKILL.md` 为准
- 仓库不保存账号密码、Cookie、Token、授权二维码或业务数据
- 涉及小红书、飞书或其他外部平台时，需要用户明确授权
- 搜索流量 Skill只生成方案和文字，不自动发布、评论或私信
- 批量发布 Skill不会猜测源文件内容、页数、目录、年份或发布状态

## 更新方式

修改某个 Skill 时，只改对应目录和必要的根 README说明。新增 Skill 时，使用新的 `yf-` 前缀并保持以下结构：

```text
yf-new-skill/
├── SKILL.md
├── README.md
└── agents/
    └── openai.yaml
```

提交前检查：

- Skill文件夹名称和 `SKILL.md` 的 `name` 是否一致
- README是否说明了输入、流程、输出和边界
- 是否误加入 Token、Cookie、二维码、账号数据或本地生成物

## 合作联系

如需定制 Skill、内容工作流或批量制作方案，可联系微信：`zhengyyff123`
