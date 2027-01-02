# omp-zh

[`oh-my-pi`](https://github.com/can1357/oh-my-pi)（命令 `omp`）的简体中文汉化**插件**。以 TypeScript 扩展方式加载，无需编译、不改动 `omp` 自身文件；关闭即恢复原始英文，无需重启。

命令名、配置键名、代码标识符、路径与产品专名保持原样，避免影响可执行性。

## 覆盖范围

| 区域 | 覆盖情况 | 生效方式 |
| --- | --- | --- |
| 设置面板 | 19.x（19.8.12）：548/548 条设置项、64 个分组、359 条选项词表；18.x：462/462 条设置项，另含 10 个标签页名与 10 条导语 | 改写 `config/registry` 的 `ui` 元数据与 `settings-defs` 的 `TAB_GROUPS`（18.x 还有 `TAB_METADATA` / `TAB_LEADS`） |
| 斜杠命令 | 97 个顶层命令 + 178 个子命令说明 | 改写 `BUILTIN_SLASH_COMMANDS_INTERNAL` 的 spec 描述 |
| 补全 / 内联提示 | 技能命令、扩展命令、状态文案 | 包裹 `addAutocompleteProvider`，只翻译说明字段 |
| 界面文案 | 对话框、命令报告、提示卡、警告行 | 包裹 `Text` 原型的 `describe()` / `render()` |
| 助手正文 | **不翻译** | 正文走 Markdown 节点，不经过 `Text`，不会被误译 |

在 `/settings` 的插件设置里打开「缺词收集」与 `/zh-cn capture on` 等价；插件启动时会合并 `omp-plugins.lock.json` 中的插件设置（优先于 `omp-zh.json`），两处都能切换收集开关。

已知边界（上游没有对应接口，插件侧无法改写）：

- 状态栏、footer / header 的自定义渲染（交互与 RPC 模式下 `setFooter` / `setHeader` 为空操作）；
- 19.x 起设置面板的标签页名与导语内联在未导出模块（`ui/overlays/settings/pages.ts`）中，插件侧拿不到引用，保持英文；设置条目、分组、选项仍是中文；
- 19.8.x 起 `pi-tui` 改为响应式 JSX 渲染，根包不再导出旧的 `Text` 组件；界面文案补丁（含缺词收集）在该版本上无法接管；
- 帮助正文、模型输出、工具原始输出（这些属于内容而非界面文案）。

上述插件覆盖不到的区域，由同仓库 **`source-patch`** 分支的源码补丁补齐：直接替换已安装 `omp` 的 `dist/cli.js`，覆盖设置页标签名与导语、对话框/面板/选择器、状态栏/dock、命令报告、安装向导等界面文案。两者互不依赖，可单独或叠加使用：

```bash
git clone -b source-patch git@github.com:red-blakTree/omp-zh.git
cd omp-zh
python3 scripts/patch-omp.py apply
```

## 环境要求

- `omp` **18.22.2** 为实测基线，**19.x 实测通过（19.9.1）**；更低版本不保证完全生效，但 `omp` 不会因版本不符拒绝加载；
- 19.8.x 起 `pi-tui` 改用响应式 JSX 渲染，根包不再导出旧 `Text` 组件，插件的界面文案补丁（含缺词收集）无法接管，设置面板、斜杠命令与补全仍生效；这部分需由 `source-patch` 分支的源码补丁补齐；
- `omp` 以 TypeScript 源码方式加载扩展，无需预编译。

## 安装

```bash
git clone git@github.com:red-blakTree/omp-zh.git
```

在 `~/.omp/agent/config.yml` 的 `extensions` 列表里加入插件入口（路径指向克隆的仓库）：

```yaml
extensions:
  - <仓库目录>/src/index.ts
```

已有其它扩展时追加一行即可，顺序无关。然后用 omp 自带命令安装：

```bash
omp plugin install <仓库目录>
```

重启 `omp`，输入 `/zh-cn` 能看到词表统计即表示插件已生效。

## 用法

| 命令 | 作用 |
| --- | --- |
| `/zh-cn` 或 `/zhcn` | 显示当前状态与词表统计 |
| `/zh-cn on` / `off` / `toggle` | 启用、关闭、切换中文界面（关闭即恢复原始英文，无需重启） |
| `/zh-cn scope all\|settings\|commands\|chrome` | 限定汉化范围，下次打开 `/settings` 生效 |
| `/zh-cn reload` | 改完词表后热重载 |
| `/zh-cn capture on\|off` | 收集未翻译的界面文案，写入 `<agentDir>/omp-zh-missing.log` |

配置保存在 `<agentDir>/omp-zh.json`，不改动 `omp` 的 `config.yml`。环境变量 `OMP_ZH=0/1` 可临时覆盖总开关。

插件还在 `/settings` 里注册了四个中文设置项（启用、范围、界面文案、缺词收集），可直接修改。

## 词表结构

```
catalog/
├── settings/            # 按设置面板标签页切片，文件名为 tab id
│   ├── appearance.json  # { "<setting.id>": ["中文标签", "中文描述"] }
│   ├── model.json
│   └── ...
├── ui.json              # tabs / leads / groups / options / exact / prefix / regex / span
└── commands.json        # { "<命令名>": "中文说明", "<命令名>:<子命令>": "中文说明" }
```

词表是纯数据，新增分片不用改代码；`src/i18n/catalog.ts` 会读取 `catalog/settings/` 下所有 `*.json` 并合并。

## 开发与校验

```bash
bun test                     # 引擎、词表结构、配置存储
bun scripts/coverage.ts       # 对照 18.22.2 设置清单，逐标签页报覆盖率
bun scripts/build-catalog.ts  # 合并快照 + 结构检查
bun scripts/extract-omp.ts <oh-my-pi 源码目录>  # 从上游源码重抽设置项与命令清单
```

`scripts/coverage.ts` 优先读运行时 registry，读不到就回退到 `scripts/snapshot/settings-18.22.2.json`（18.22.2 离线快照），存在缺口时退出码为 1，适合放进 CI。

## 版本与兼容

`engines.omp` 声明 `>=18.22.2`，但这不是加载门槛：`omp` 加载扩展时只做「import 模块 → 调用导出的工厂函数」，不校验 `engines`。

决定汉化是否生效的是以下上游接口。插件对每处都做了防御式降级——接口变了只是该区域退回英文，不会让 `omp` 启动失败：

| 上游变化 | 结果 |
| --- | --- |
| 新增设置项 / 命令 / 文案 | 照常工作；新条目显示英文，用 `capture` 收集后补词表即可 |
| 设置项 id 改名或删除 | 旧词条失效但不报错，`scripts/coverage.ts` 会逐条列出缺口 |
| `config/registry` 或设置项 `ui` 结构变化 | 设置面板退回英文 |
| `settings-defs` 模块迁移 | **已处理**：19.x 从 `@oh-my-pi/pi-tui/overlays/settings-defs` 迁至 `@oh-my-pi/pi-coding-agent/config/settings-defs`，插件按候选路径动态解析，18.x / 19.x 双兼容；若未来再移除，标签页名、导语、分组退回英文，设置条目仍为中文 |
| `BUILTIN_SLASH_COMMANDS_INTERNAL` 改名 | 命令说明退回英文，命令本身照常可用 |
| 根包不再导出 `Text` | 对话框、命令报告等界面文案退回英文 |
| 任一注入面在运行时抛异常 | 只有该区域降级，`/zh-cn status` 显示「降级（上游接口不匹配）」，其余区域继续中文 |

升级 `omp` 后的自查顺序：

```bash
bun scripts/extract-omp.ts <oh-my-pi 源码目录>
bun scripts/coverage.ts
```

再在 `omp` 里执行 `/zh-cn status` 看改写数量，必要时用 `/zh-cn capture on` 把漏掉的界面文案收集到 `<agentDir>/omp-zh-missing.log`。

所有改写都记录还原点，`/zh-cn off` 会逐条还原，不会留下半汉化状态。

## 许可

MIT，见 `LICENSE`。
