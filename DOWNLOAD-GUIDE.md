# 下载操作标准步骤 / Download Playbook

> 适用版本：Novel Downloader v0.5.0
> 所有命令均在项目根目录 `~/Documents/Projects/novel_downloader` 下执行

---

## 一、标准流程（四步）

### 第 0 步：确认环境（每次开新终端做一次）

```bash
cd ~/Documents/Projects/novel_downloader
./venv/bin/python novel_download.py --version
```

预期输出 `novel_download 0.5.0`。

> **为什么要用 `./venv/bin/python`**：依赖（requests / beautifulsoup4）装在 `venv` 里，
> 系统 `python3` 没有。也可以先 `source venv/bin/activate` 之后直接用 `python`。

---

### 第 1 步：先看目录（强烈建议，几秒钟）

```bash
./venv/bin/python novel_download.py \
  --url "<目录页网址>" \
  --cookies cookies_<站点>.json \
  --dry-run --start <起> --end <止>
```

`--dry-run` 只解析目录、不下载正文，用来确认三件事：

1. **目标章节是否存在** —— 会显示每章标题；若某章显示 `[目录中不存在]`，说明站点本身缺章；
2. **章号是否对得上** —— 脚本默认按「第X章」的章号选章，不是按位置；
3. **目录是否被完整覆盖** —— 注意日志里的 `目录解析完成：共 N 章`。

---

### 第 2 步：正式下载

```bash
./venv/bin/python novel_download.py \
  --url "<目录页网址>" \
  --cookies cookies_<站点>.json \
  [--all-pages] \
  --start <起> --end <止> \
  --workers 2 --delay 3 \
  --output "<书名>_<起>-<止>章.txt"
```

---

### 第 3 步：检查结果，必要时补齐

看屏幕最后的汇总：

```
完成：应有 51 章，成功 50 章，失败 1 章。
```

- **失败 0 章** → 完成，打开 txt 检查排版即可；
- **有失败章节** → 等半分钟，用 `--resume` 补齐（只请求缺失的章节）：

```bash
./venv/bin/python novel_download.py \
  --url "<目录页网址>" \
  --cookies cookies_<站点>.json \
  [--all-pages] --start <起> --end <止> \
  --workers 1 --delay 6 --resume \
  --output "<同一个输出文件>"
```

> `--resume` 的**输出文件必须与第一次完全相同**，它靠读这个文件判断哪些章已完成。

---

## 二、参数怎么选

| 参数 | 何时必须 | 说明 |
| --- | --- | --- |
| `--url` | 总是 | 换成你要下的小说**目录页** |
| `--cookies` | 多站点时 | 每个站点用不同 Cookie 文件，互不干扰 |
| **`--all-pages`** | **目录有多页时** | 不加只能拿到第 1 页，后面的章节会显示“不存在” |
| `--start` / `--end` | 总是 | 章节区间，含首尾；默认 1–100 |
| `--all` | 全本时 | 目录中的全部章节 |
| `--dry-run` | 第 1 步 | 只解析目录 |
| `--resume` | 第 3 步 | 跳过已下载章节 |
| `--workers` | 看站点 | 默认 6；站点限流就降到 1–3 |
| `--delay` | 看站点 | 默认 0.8 秒；遇 429 就调到 3–6 |
| `--cache-dir` | 可选 | 页面缓存，重跑/续传时省请求 |
| `--by-order` | 少见 | 标题没有「第X章」格式时，按目录顺序取 |
| `--no-range-api` | 少见 | 跳过站点的分章下拉区间 |

### 怎么判断“目录有多页”

打开目录页看底部翻页，出现「第 1/4 页」「下一页」这类就是多页。也可以看第 1 步 `--dry-run` 的日志：若显示 `共 N 章` 且最后一章远小于你想要的章号，基本就是漏了分页。

---

## 三、两个站点速查

### A. book.washai.net（目录 4 页，限流较严）

```bash
# 第 1 步：看目录
./venv/bin/python novel_download.py \
  --url https://book.washai.net/book/indexList/1262260513468566516/1.html \
  --cookies cookies_washai.json --all-pages --dry-run --start 350 --end 400

# 第 2 步：下载
./venv/bin/python novel_download.py \
  --url https://book.washai.net/book/indexList/1262260513468566516/1.html \
  --cookies cookies_washai.json --all-pages \
  --start 350 --end 400 --workers 2 --delay 3 \
  --output "小说_350-400章.txt"
```

- 入口必须用 **`/1.html`**；`/4.html` 的「下一页」是隐藏的，脚本无法继续翻页
- 该站会返回 **HTTP 429**，务必 `--workers 2 --delay 3`，失败后 `--resume` 补

### B. www.shuhaoxs.com（目录页带“分章区间”下拉）

```bash
./venv/bin/python novel_download.py \
  --url https://www.shuhaoxs.com/chapter/t0yp00p.html \
  --start 350 --end 400 \
  --output "小说_350-400章.txt"
```

- 该站有「1-100 / 101-200 / …」下拉菜单，脚本会**自动**通过加密接口抓取全部区间，**不需要** `--all-pages`
- 首次运行可能要求输入一次验证码（终端会显示），之后 Cookie 自动复用
- 该站目录**缺第 96 章**，属站点数据问题，脚本会如实标记

---

## 四、退出码对照

| 码 | 含义 | 怎么办 |
| --- | --- | --- |
| 0 | 成功 | — |
| 1 | 部分章节失败 | 用 `--resume` 补齐 |
| 2 | 参数错误 | 检查 `--start` / `--end` |
| 3 | 验证码失败/非交互终端 | 在真实终端里运行，手动输入验证码 |
| 4 | robots.txt 不允许 | 确认合规后可加 `--ignore-robots` |
| 5 | 网络错误 | 检查网络；浏览器能开而脚本不能，多为站点封当前 IP |
| 6 | 缺少依赖 | `pip install -r requirements.txt` |
| 7 | 分章接口未取到章节 | 站点加密密钥可能更新，或加 `--no-range-api` 只下默认区间 |

---

## 五、常见问题

**Q：下载后发现有章节重复或内容错位？**
用 v0.5.0 已修复。旧版本生成的文件请删掉重新下载，不要对旧文件用 `--resume`。

**Q：日志不停出现 `服务器返回 429`？**
站点在限流。降低并发、拉长间隔：`--workers 1 --delay 6`，并等几分钟再跑。

**Q：显示大量 `[目录中不存在]`？**
多半是漏了 `--all-pages`；若加了仍缺，则是站点目录本身缺章。

**Q：想下整本书？**
把 `--start/--end` 换成 `--all`，其余不变。

**Q：想以后重跑更快？**
加 `--cache-dir .novel_cache`，已抓过的页面会直接命中缓存。
