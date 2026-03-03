# Picture Book Maker

一个功能完整的绘本制作工具，支持从主题策划、故事创作、角色设定到分镜设计和最终打包输出的完整流程。

## 支持平台

### 🟢 Coze 智能体

本技能专门针对 Coze 平台优化，提供完整的技能包格式。

## 目录结构

```
projects/
├── picture-book-maker/          # Coze Skill 主目录
│   ├── SKILL.md                 # 技能入口文件
│   ├── scripts/                 # 可执行脚本
│   │   └── pack-book.py        # 绘本打包工具
│   └── references/              # 参考文档
│       ├── story-template.md
│       └── page-guide.md
├── picture-book-maker.skill     # Coze技能包（打包产物）
└── README.md                   # 本文件
```

## 核心功能

- ✅ 完整的绘本制作流程
- ✅ 支持封面、翻页动画、响应式设计
- ✅ 支持本地图片和URL图片
- ✅ 自动重试机制（下载失败时重试3次）
- ✅ 图片验证（检测HTML错误页面）
- ✅ 中英双语支持
- ✅ 宽屏/竖屏自适应

## 依赖

- Python 3.7+
- requests >= 2.28.0

## 文档

- **完整说明**: `picture-book-maker/SKILL.md`

## 使用示例

### 1. 创建绘本目录

```
./picture-book-output/my-book/
├── metadata.json          # 元数据文件
└── pages/                 # 页面图片目录
    ├── page-01.png
    └── page-02.png
```

### 2. 配置 metadata.json

```json
{
  "title": "我的绘本",
  "author": "张三",
  "description": "一个温馨的友谊故事",
  "pages": [
    {
      "image": "https://example.com/page-01.png",
      "text_cn": "小猫和小老鼠是最好的朋友。",
      "text_en": "The little cat and the little mouse are best friends."
    },
    {
      "image": "https://example.com/page-02.png",
      "text_cn": "他们一起分享奶酪。",
      "text_en": "They share cheese together."
    }
  ]
}
```

### 3. 打包绘本

```bash
python picture-book-maker/scripts/pack-book.py \
  --input ./picture-book-output/my-book \
  --output ./picture-book-output/my-book/book.html
```

## 版本历史

- v1.0.0 (2025-02-27)
  - 初始版本
  - 支持 Coze 平台
  - 完整的绘本制作流程
  - 图片下载和重试功能
  - 响应式设计和翻页动画

## 许可证

MIT License
