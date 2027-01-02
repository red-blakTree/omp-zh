# omp-zh · 源码补丁

[`oh-my-pi`](https://github.com/can1357/oh-my-pi)（命令 `omp`）的简体中文**源码补丁**词表与替换脚本。本分支只做一件事：直接改写已安装 `omp` 的 `dist/cli.js`，把插件运行时够不着的界面文案替换成中文。

插件形式的汉化在 `main` 分支，两者互不依赖，可单独使用，也可叠加。

## 原理

`omp` 的打包产物 `dist/cli.js` 是纯 ASCII 的 JS 文件。脚本按区域词表逐条做精确子串替换，把英文界面文案换成 `\uXXXX` 转义形式的中文：

- 只替换带锚点的静态片段（字段 `label:"…"`、span `t:"…"`、模板 `${` 锚定），不动命令名、配置键名、代码标识符、路径与产品专名；
- 中文一律写为 `\uXXXX` 转义，避免 bun 对大文件按 latin1 解码导致乱码；
- 替换前自动备份 `dist/cli.js.bak-<版本>`，写后跑 `omp --version` 冒烟，失败自动还原；
- 按 `from` 长度降序应用，重复执行幂等。

覆盖设置页标签名与导语、对话框/面板/选择器、状态栏/dock、命令报告、安装向导、快捷键帮助、工具视图标题等。不翻译 CLI 帮助正文、助手正文、模型输出与工具原始输出（这些属于内容而非界面文案）。

## 环境要求

- Python 3.10+（脚本使用 `dict | None` 等类型注解）；
- 已安装 `omp`，`which omp` 可解析到 `@oh-my-pi/pi-coding-agent/dist/cli.js`；
- 词表按版本分目录放在 `patch/areas-<版本>/`，当前最新为 **19.9.1**（2256 条），另有 19.8.16 / 19.8.15 / 19.8.14。

## 安装

```bash
git clone -b feat/omp-19.8.12-catalog git@github.com:red-blakTree/omp-zh.git
cd omp-zh
python3 scripts/patch-omp.py apply
```

脚本自动读取 `omp` 的版本并定位 `patch/areas-<版本>/`；若当前版本尚无对应词表，用 `--table` 指定最接近的版本目录，例如：

```bash
python3 scripts/patch-omp.py apply --table patch/areas-19.9.1
```

输出 `冒烟测试通过` 即安装完成。重启 `omp` 后界面生效。

## 命令

| 命令 | 作用 |
| --- | --- |
| `python3 scripts/patch-omp.py dry-run` | 只报告每条词表的命中情况，不写文件 |
| `python3 scripts/patch-omp.py apply` | 应用补丁：自动备份、写入、冒烟、失败还原 |
| `python3 scripts/patch-omp.py status` | 按区域统计：待替换 / 已应用 / 未命中 |
| `python3 scripts/patch-omp.py restore` | 从 `dist/cli.js.bak-<版本>` 还原原始文件 |
| `python3 scripts/audit-patch.py` | 词表审计：未命中、子串重叠、原始中文字节（只读） |
| `python3 scripts/extract-chrome.py` | 从上游 `src/` 重抽 chrome 候选并核对 `cli.js` 命中 |
| `python3 scripts/extract-remaining.py` | 在已打补丁的 `cli.js` 上提取剩余未汉化候选 |

以上命令均支持 `--table <目录>` 指定词表；`extract-chrome.py` / `extract-remaining.py` 还支持 `--omp <pi-coding-agent 包目录>` 覆盖 `omp` 定位。

## 词表约定

词表按区域分文件放在 `patch/areas-<版本>/`，每个 JSON 文件形如：

```json
{
  "area": "welcome",
  "note": "欢迎页与更新提示。",
  "entries": [
    { "from": "t:\" next launch\"", "to": "t:\" 下次启动\"" }
  ]
}
```

- `from` 必须是 `dist/cli.js` 中的精确子串且带锚点；裸词会误伤标识符与数据值；
- `to` 中的中文写为 `\uXXXX`（`patch-omp.py` 自动处理转义），加载时强校验：`from` 不得是 `to` 的子串、字段条目须保留键名与引号包装、未转义反引号数量须一致；
- 候选由 `extract-chrome.py` 初次建表、`extract-remaining.py` 后续增补，人工核对上下文后整理成条目。

## 升级 omp 后

`omp` 升级后混淆变量名与文案会变化，旧词表会出现未命中。按序更新：

```bash
python3 scripts/extract-chrome.py                 # 若本地有上游 src/，重抽候选
python3 scripts/extract-remaining.py              # 提取剩余未译候选（默认 --scope ui）
python3 scripts/patch-omp.py dry-run --table patch/areas-<旧版本>   # 列出未命中条目
# 按新版本实际形态整理出 patch/areas-<新版本>/
python3 scripts/audit-patch.py --table patch/areas-<新版本>
python3 scripts/patch-omp.py restore --table patch/areas-<新版本>
python3 scripts/patch-omp.py apply --table patch/areas-<新版本>
```

备份按版本命名，互不覆盖；`restore` 只还原该版本对应的备份。

## 许可

MIT，见 `LICENSE`。
