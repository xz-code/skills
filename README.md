# skills

面向 Claude Code 的个人技能仓库,沉淀日常开发中高频复用的工作流与提示词,附带常用 MCP 配置示例。

## 当前包含的 skills

| Skill | 说明 |
| --- | --- |
| **grilling** | 以设计树 + frontier 分轮追问的方式对方案做深度压力测试,直到达成共识;`grill-me` 是它的快捷入口 |
| **apifox-import** | 接口文档平台 OpenAPI 批量导入助手,处理导入接口的静默失败坑 |
| **find-skills** | 技能发现与安装助手,当用户询问"怎么实现 X""有没有相关的 skill"时自动触发 |
| **skill-monitor** | 用 GitHub URL 监控远程仓库目录的文件变更,生成变更摘要,由用户决定是否更新(来自 [bd-dxg/skills](https://github.com/bd-dxg/skills),原样收录) |

## 仓库结构

```text
skills/
├─ grilling/
├─ grill-me/
├─ find-skills/
├─ apifox-import/
├─ skill-monitor/
├─ mcp.json
└─ LICENSE
```

## 安装

把单个 skill 文件夹拷贝到 `~/.claude/skills/` 下即可:

```bash
cp -r grilling ~/.claude/skills/
```

也可以用 skills CLI 从本仓库直接安装:

```bash
npx skills add xz-code/skills@grilling
```

## MCP 配置

[mcp.json](mcp.json) 提供常用 MCP server 的配置写法示例,需要的 server 可直接抄进 `~/.claude.json` 的 `mcpServers` 字段或项目级 `.mcp.json`。含 API key 的 server 用 `<YOUR_API_KEY>` 占位符标示,替换成自己的 key 再用。

## 约定

- 所有 skill 说明与注释使用简体中文
- 仓库内容做了数据脱敏:不包含公司名、内网地址、真实密钥
