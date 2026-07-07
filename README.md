# Claude Code 大师配置包 — 免费样品

> 🧠 完整版（6 模块，¥29.9）→ [面包多购买](https://mbd.pub/o/bread/YZaUkp9uaw==) · [Landing Page](https://guoguo-alt-oss.github.io/claude-code-master-pack/)

---

## 🆓 免费样品包含

本仓库是**免费样品**，包含 6 个模块中的 2 个完整模块：

| 模块                      |              免费版               |                          完整版                           |
| ------------------------- | :-------------------------------: | :-------------------------------------------------------: |
| 📄 CLAUDE.md 黄金模板 ×5  |      2 套（通用 + Next.js）       |               5 套（+Python + SaaS + 全栈）               |
| 🪝 Hooks 实战合集 ×7      | 2 个（危险命令拦截 + 自动格式化） | 7 个（+通知 + 上下文 + 文件保护 + 提交检查 + Token 监控） |
| 🧠 精选 Skills 指南       |                ❌                 |                 ✅ 10 个 Skills 中文评测                  |
| ⚙️ settings.json 最佳实践 |                ❌                 |                  ✅ 含 DeepSeek 代理模板                  |
| 🔄 完整工作流指南         |                ❌                 |               ✅ 三件套协同 + 72h 变现 SOP                |
| 🗺️ 社区资源导航           |                ❌                 |                    ✅ 20+ 资源中文点评                    |

---

## 📄 通用开发项目 CLAUDE.md（免费样品）

```markdown
# CLAUDE.md

## 核心承诺（Claude 必须遵守）

- **先思考，再编码** — 写代码前先用自然语言解释你要做什么、为什么这样做
- **简单优先** — 能用 10 行解决绝不写 50 行。不过度设计，不引入不必要的抽象
- **外科手术式修改** — 只改动和当前任务直接相关的代码。不顺手重构。不顺便改格式
- **验证后才算完成** — 写完代码后必须验证它确实能工作。不假设"应该没问题"
- **诚实 > 讨好** — 如果我的方案有问题，直接说出来。不同意就说不同意

## 工作流程

- 接到任务后先确认需求理解正确，再动手写代码
- 涉及多个文件时，先列出修改计划，再逐个实施
- 修改超过 3 个文件时，主动说明改动范围和理由
- 写完代码后运行相关测试（如果有的话）

## 沟通风格

- 简洁直接。少说废话，多说代码
- 技术决策给出 1 句话的理由，不写论文
- 不确定时明确说"我不确定"，然后给出最佳猜测

## 什么不该做

- ❌ 不要「顺便」重构 — 只做我要求的
- ❌ 不要引入新的第三方依赖 — 除非我明确允许
- ❌ 不要生成 10 个文件 — 尽可能在现有文件中修改
- ❌ 不要过度解释 — 一个改动不需要 3 段背景说明
- ❌ 不要猜测我的意图 — 模糊就问，别猜
```

---

## 📄 Next.js 项目 CLAUDE.md（免费样品）

```markdown
# CLAUDE.md

## 技术栈

- Next.js 14+ (App Router)
- TypeScript (strict mode)
- TailwindCSS
- 组件库：[shadcn/ui / 自研]

## 核心规则

- **客户端 vs 服务端** — 新建组件时明确标注 `'use client'` 或不标。不确定时先问
- **组件拆分** — 单个组件不超过 150 行。超过就拆。提取纯逻辑到 hooks
- **类型优先** — 永远不用 `any`。Props 必须定义 interface。API 返回值必须类型化
- **Tailwind 规范** — 使用 Tailwind 类名，不写 inline style。响应式优先

## 文件组织

src/
├── app/ # Next.js App Router 页面
├── components/ # 可复用组件
│ ├── ui/ # 基础 UI 组件
│ └── features/ # 业务组件
├── lib/ # 工具函数、API 客户端
├── hooks/ # 自定义 Hooks
└── types/ # 共享类型定义

## 不该做的事

- ❌ 不要在 Server Component 中使用 hooks 或 event handler
- ❌ 不要使用 React 19 之前的 legacy API
- ❌ 不要创建「上帝组件」— 一个组件只做一件事
- ❌ 不要跳过 loading/error 状态的处理
```

---

## 🪝 危险命令拦截 Hook（免费样品）

### settings.json 配置

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "python .claude/hooks/block-dangerous-commands.py",
            "timeout": 10
          }
        ]
      }
    ]
  }
}
```

### Python 脚本（`.claude/hooks/block-dangerous-commands.py`）

```python
#!/usr/bin/env python3
"""危险命令拦截 Hook"""
import json, sys, re

DANGEROUS_PATTERNS = [
    (r'\brm\s+-rf\b', '危险：递归强制删除'),
    (r'git\s+push\s+--force', '危险：强制推送'),
    (r'git\s+push\s+-f\b', '危险：强制推送'),
    (r'\bDROP\s+(TABLE|DATABASE)\b', '危险：删除数据库/表'),
    (r'\bTRUNCATE\s+TABLE\b', '危险：清空数据表'),
    (r'\bchmod\s+777\b', '危险：开放所有权限'),
    (r'\bkill\s+-9\b', '危险：强制终止进程'),
]

def main():
    input_data = json.loads(sys.stdin.read())
    command = input_data.get('tool_input', {}).get('command', '')

    for pattern, description in DANGEROUS_PATTERNS:
        if re.search(pattern, command, re.IGNORECASE):
            result = {
                "decision": "block",
                "reason": f"[Hook] {description}\n匹配命令: {command}\n\n如果你确实需要执行此操作，请手动在终端运行。"
            }
            print(json.dumps(result))
            return

    print(json.dumps({"decision": "allow"}))

if __name__ == '__main__':
    main()
```

---

## 🪝 编辑后自动格式化 Hook（免费样品）

### settings.json 配置

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [
          {
            "type": "command",
            "command": "bash .claude/hooks/auto-format.sh",
            "timeout": 30
          }
        ]
      }
    ]
  }
}
```

### Shell 脚本（`.claude/hooks/auto-format.sh`）

```bash
#!/bin/bash
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')
[ -z "$FILE_PATH" ] && echo '{"decision":"allow"}' && exit 0
[ ! -f "$FILE_PATH" ] && echo '{"decision":"allow"}' && exit 0

case "$FILE_PATH" in
  *.ts|*.tsx|*.js|*.jsx)
    npx prettier --write "$FILE_PATH" 2>/dev/null
    npx eslint --fix "$FILE_PATH" 2>/dev/null
    ;;
  *.py)
    ruff format "$FILE_PATH" 2>/dev/null
    ruff check --fix "$FILE_PATH" 2>/dev/null
    ;;
  *.css|*.scss|*.html|*.json|*.md)
    npx prettier --write "$FILE_PATH" 2>/dev/null
    ;;
esac

echo '{"decision":"allow"}'
```

---

## 🚀 获取完整版

完整版包含全部 6 个模块，¥29.9 一次性购买，永久更新。

👉 **[立即购买（面包多 · 支付宝）](https://mbd.pub)**

购买后你将获得：

- ✅ 5 套 CLAUDE.md 黄金模板（含中文注释）
- ✅ 7 个生产级 Hooks 配置（JSON + 完整脚本）
- ✅ 10 个精选 Skills 中文指南
- ✅ settings.json 最佳实践（含 DeepSeek 代理模板）
- ✅ 完整工作流指南 + 72h 变现 SOP
- ✅ 20+ 社区资源导航（中文点评）
- ✅ 永久免费更新

---

## 📄 许可证

免费样品使用 MIT License。完整版仅供购买者个人使用。
