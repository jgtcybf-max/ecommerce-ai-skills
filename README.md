# 电商 AI 技能库 · 一双鞋，从选款到复盘

**同一双短靴，第一条拍「裤脚放下来还能看到什么」，第二条拍「黑色和棕色怎么选」。第三条拍什么？如果镜头给不出新答案，先开补拍单。**

这套技能写给做商品、写脚本、拍视频、管店铺的人。每项从一个具体问题出发，写明要给 AI 什么材料、拿回来什么结果，以及交付前怎么检查。

**[24 个公开技能](#公开技能)**　·　**[212 项技能与工具索引](CATALOG.md)**　·　**[从一张商品卡跑完整个案例](EXAMPLE.md)**　·　[JSON 目录](catalog.json)

## 为什么做这个项目

女鞋换季上新，一款鞋会同时出现好几种颜色和内里。选款看商品表，拍摄看样鞋，剪辑看文件名，运营看平台回执。一双鞋在四个人手里，可能有四种叫法。

最贵的一次返工，往往始于一个很小的错位。脚本说的是加里款，画面拍的是单里款。剪辑把同一段视频复制到发布文件夹，日报就多算了一条。后台已经收到视频，谁也说不准顾客能不能看到商品卡。

我们把这些交接点写成独立的技能。**一款鞋用货号和变体对齐，一句卖点用镜头证明，一条发布记录用实际回执核对。** 做服饰、箱包或家居的团队，也可以换掉案例里的商品字段，沿用这套检查方法。

## 先用一条试试

打开[短视频脚本](skills/short-video-copy-script/SKILL.md)，把正文连同下面这段需求放进助手。

> A01 是棕色方头短靴。有三个已授权镜头，M1 是牛仔裤正面走近，M2 是同一条牛仔裤的侧面落脚，M3 是裙装全身。请给出两条不同角度的脚本，注明对应镜头。没有跟高、材质或试穿反馈。

| 选题 | 镜头怎么接 | 可直接试读的第一句 |
| --- | --- | --- |
| 裤脚与鞋头 | M1 走近，落脚切 M2，停在裤脚下缘 | 「裤脚放下来，先露出来的是这个小方头。」 |
| 裙装和裤装 | M3 全身先交代比例，再用 M1 对比裤装 | 「同一双棕色短靴，配裙子和牛仔裤，你选哪一套？」 |

这里只演示选题。两个方案都用了 M1，实际批量制作前还要核对重复画面。想继续核对素材、补拍和发布，见[完整示例](EXAMPLE.md)。

## 公开技能

下面每个链接都能直接打开一份 `SKILL.md`。按当前交付物选一项即可。

| 我在做什么 | 选择对应技能 |
| --- | --- |
| 商品与选款 | [将商品图按用途整理成清单](skills/douyin-product-image-export/SKILL.md) · [读懂店铺榜单的销量口径](skills/douyin-shop-sales-ranking/SKILL.md) · [将已匹配的同款记录整理成催审表](skills/pdd-baiyi-cuishen-table/SKILL.md) · [核对跨平台同款与规格](skills/pdd-douyin-review-fill/SKILL.md) · [让每一行选品表配到正确的鞋图](skills/shoe-template-image-fill/SKILL.md) · [核对当前店铺与工作目标](skills/pdd-shop-switch/SKILL.md) |
| 脚本与拍摄 | [按鞋款展示方式筛对标片](skills/douyin-similar-video-finder/SKILL.md) · [把参考视频改写成可拍的女鞋分镜](skills/douyin-shoe-video-recreate/SKILL.md) · [将一个卖点写成商品卡和口播](skills/douyin-kuaishou-copy/SKILL.md) · [让每句带货口播都有画面证据](skills/douyin-video-script/SKILL.md) · [让穿搭场景替鞋子说话](skills/douyin-womens-shoes-emotion-copy/SKILL.md) · [把一组素材写成不同叙事的短脚本](skills/short-video-copy-script/SKILL.md) |
| 制作与验收 | [把货号和参考片整理成剪辑单](skills/daily-editing-tasks/SKILL.md) · [按镜头安排批量换鞋测试](skills/superdirector-batch-shoe-replace/SKILL.md) · [为画布导入准备素材对照表](skills/superdirector-canvas-upload/SKILL.md) · [为单条换鞋镜头写替换要求](skills/superdirector-canvas-video-replace/SKILL.md) · [把一段长片切成连续可校验的小段](skills/video-splitter/SKILL.md) · [检查生成提示词和卖点文案](skills/prompt-audit/SKILL.md) |
| 发布与复盘 | [把当天的操作分成完成、待验和阻塞](skills/daily-work-review/SKILL.md) · [把多店日报拆到可核对的单店](skills/six-shop-daily/SKILL.md) · [核对发布账号、作品和商品卡](skills/douyin-multi-browser-publish-cart/SKILL.md) |
| 交接与选工具 | [让下一位接手人看懂上一步](skills/local-ai-handoff/SKILL.md) · [检查接手的提示词是否对得上素材](skills/handoff-audit/SKILL.md) · [根据交付物选择技能](skills/tao-commerce-workbench/SKILL.md) |

## 使用方式

- **直接阅读**　将一份技能正文和脱敏材料一起提供给助手。先用示例核对输出能否回答业务问题。
- **接入支持 SKILL.md 的工具**　下载仓库，选择 `skills/` 下需要的子目录，按工具文档复制到技能目录。保留子目录和文件名，遇到同名技能先比较内容，避免覆盖原版本。
- **自己做检索**　[目录数据](catalog.json)中，`edition` 为 `guide` 的条目带有本仓库相对路径。`index` 仅供发现工具。`entry` 记录发现渠道，`url` 为空代表没有列出已核对的公开仓库链接。

## 公开范围

24 份公开版依据业务场景重新编写，示例为虚构材料。仓库提供做事的方法、交付格式与检查步骤。涉及表格、视频或业务后台时，需要使用者自行提供合适的工具和授权。仅凭阅读技能无法执行平台操作。

[完整目录](CATALOG.md)还收录 188 个外部、系统或仅登记的工具。保留来源线索和用途，不打包第三方实现、账号配置、真实订单、投放数据或音视频。目录里的同名入口合并展示，来源不详会标为待核。收录不代表已经逐一实测或获得再分发许可。

相关项目　[爆量工作台 · Windows 桌面应用公开框架](https://github.com/jgtcybf-max/shoe-studio-personal)，可查看这套工作方式如何分成桌面模块。
