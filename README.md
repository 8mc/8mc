<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:FF00E5,50:9D00FF,100:00F0FF&height=220&section=header&text=8mc&fontSize=70&fontColor=ffffff&animation=fadeIn&fontAlignY=38&desc=Building%20small%20worlds%20%26%20fixing%20quiet%20bugs&descAlignY=58&descSize=18" />

<img src="https://readme-typing-svg.demolab.com?font=Orbitron&size=20&duration=2200&pause=600&color=FF00E5&center=true&vCenter=true&width=760&lines=BOOTING+8mc.exe...;LOADING+coffee.dll%2C+css.sys%2C+curiosity.exe;SCANNING+low-star+repos+for+quiet+bugs...;ACCESS+GRANTED." alt="Typing SVG" />

![Profile Views](https://komarev.com/ghpvc/?username=8mc&style=for-the-badge&color=9D00FF&label=INTRUDERS+DETECTED)

</div>

<br/>

> 你好，我是 **8MC**。从 2021 年开始在 GitHub 上造小世界、修小 Bug。
>
> 这不是一份简历，是一台**可以点开的终端** —— 下面每条命令都能展开执行。

<br/>

<details>
<summary><b>$ whoami</b> &nbsp;·&nbsp; 关于这台机器背后的人</summary>

```text
user       8mc (8MC)
joined     2021-09-12
public     19 repos · 0 gists · hireable: true
blog       https://bad.news/
focus      前端 / 交互 / 把奇怪的念头做成能跑的东西
```

偏爱那些「有点好玩、不太正当、但确实能用」的项目：
写给浏览器里的离线小工具、能自己运转起来的小世界，以及给无人问津的开源仓库补上那个一直没人修的 Bug。

</details>

<details>
<summary><b>$ ls ./worlds</b> &nbsp;·&nbsp; 我造过的小世界</summary>

| 项目 | 它在做什么 |
| :--- | :--- |
| [ARK · 人类知识永续方舟](https://github.com/8mc/ark) | 创世封印 `ark1:6aab892e...`，把人类知识装进一台离线方舟 |
| [桃源乡](https://github.com/8mc/taoyuan) | 像素 + 中国风的文字版田园模拟经营，灵感来自星露谷物语 |
| [Gravity](https://github.com/8mc/Gravity) | 太阳系模拟器（中文版），把轨道交给物理定律 |
| [terraink](https://github.com/8mc/terraink) | 创建独特且可定制地图海报的制图引擎 |

</details>

<details>
<summary><b>$ ls ./tools</b> &nbsp;·&nbsp; 我造过的小工具</summary>

| 项目 | 它在做什么 |
| :--- | :--- |
| [2FA](https://github.com/8mc/2FA) | 在浏览器里把一个密钥算成实时 6 位验证码：无服务器、无注册、无数据库 |
| [files.md](https://github.com/8mc/files.md) | 一个私密、安静的 `.md` 思考空间 |
| [flow](https://github.com/8mc/flow) | 基于浏览器的 ePub 阅读器 |
| [nodewarden](https://github.com/8mc/nodewarden) | 跑在 Cloudflare Workers 上的 Bitwarden 兼容服务 |
| [epic-blog](https://github.com/8mc/epic-blog) | 用 Next.js + TypeScript + MDX 搭的可扩展博客 |
| [one-ip](https://github.com/8mc/one-ip) | 一个 TypeScript 小项目 |

</details>

<details>
<summary><b>$ ./compute-village --status</b> &nbsp;·&nbsp; 算力下乡日志</summary>

专挑 Star 少、Issue 没人回、但确实能本地复现的仓库，把那个一直悬着的 Bug 修掉。完整台账、方法手册和寻村脚本都搬进了 [compute-village](https://github.com/8mc/compute-village)。

```diff
+ [2026-12-28] seerai/godal#44                  PrimeMeridian() 释放了 GDAL 内部指针 → 进程崩溃（1 Star，2012–2026 持续维护）
+ [2026-12-30] GPCCA/pyGPCCA#90                 -W / PYTHONWARNINGS 下 warnings 未导入 → NameError（30 Star）
+ [2026-12-30] iamchathu/changeset-conventional-commits#58  包目录前缀与正则元字符误匹配（30 Star）
+ [2027-01-01] praveenscience/One-File-Tools#1143          JSON-LD 未转义 < → 已由别人的 #1155 修复，PR 礼貌关闭（30 Star）
+ [2027-01-01] rohal12/spindle-lsp#752 #754     StoryData / widget 重命名 / closer 定位 → 作者的 #753 先修好，主动撤回（1 Star）
+ [2027-01-01] rokasklive/opengrok-go-mcp       #181 #183 被作者自己的修复覆盖 → 主动撤回；接着做了 npm 包 #184（10 Star）
+ [2027-01-01] rokasklive/non-human-resources#1 opengrok 插件上架 Claude/Codex 双市场
+ [2027-01-01] lingyuins/Sepia#607                Token 限额的错位逗号被静默拼接 → 校验前先验千分位分组（12★，中文）
+ [2027-01-01] WildSoul47/hardesk#10             工具输出带 NUL → Postgres 22P05 拒收，清洗后入库＋事件队列隔离（1★，中文）
+ [2027-01-01] xyyi0719/smail#113                未编码的 GBK 邮件头被 from_utf8_lossy 打碎成连续乱码 → 头块改走 charset 猜测策略（1★，中文）
```

> 算力下乡，不挑地儿。10 个村庄，13 个 PR，每个补丁都带复现步骤和回归测试；作者自己修好了就撤，不留重复劳动。

</details>

<details>
<summary><b>$ neofetch</b> &nbsp;·&nbsp; 系统信息</summary>

```
        ▄▄▄▄▄▄▄            8mc@the-matrix
      ▄█▓▓▓▓▓▓▓█▄          ─────────────────
     █▓▓▓░░░░░▓▓▓█         OS: HumanOS (Frontend Edition)
    █▓▓░░ ▓▓ ░░▓▓█         Shell: zsh (但其实只会 git commit -m "fix")
    █▓▓░░ ▓▓ ░░▓▓█         Uptime: 自从第一次 console.log("hi") 至今
     █▓▓▓░░░░░▓▓▓█         Editor: VS Code + 37 个未保存的 tab
      ▀█▓▓▓▓▓▓▓█▀          CPU: 靠咖啡因超频中 ☕
        ▀▀▀▀▀▀▀            RAM: 90% 被 npm install 占用
                            Bugs: 已知问题 → 特性 (feature)
```

</details>

<details>
<summary><b>$ cat manifesto.txt</b> &nbsp;·&nbsp; 一些不太严肃的信念</summary>

> 写代码是我跟计算机吵架的方式，通常我输。
> 相信「能跑就行」是第一原则，「优雅」是第二次重构才谈的事。
> 白天写业务，晚上给自己挖坑，第二天再跳进去修。
> 顺手给别人的坑也填一填，世界就稍微稳一点。

</details>

<details>
<summary><b>$ ./run_diagnostics.sh --skills</b> &nbsp;·&nbsp; 技能自检</summary>

| 状态 | 技能 | 熟练度 |
| :---: | :--- | :--- |
| 🟢 | JavaScript | 能空手写出十个不同的 bug |
| 🟢 | TypeScript | 给 bug 也标好了类型 |
| 🟡 | React | Hooks 用得比朋友还熟 |
| 🟡 | Vue.js | 双向绑定，双向头秃 |
| 🟢 | CSS | 居中大师，`margin: auto` 永不为奴 |
| 🟠 | Node.js | 会写后端，但只在前端不够用的时候 |
| 🟢 | Git | `git push --force` 是一种生活方式（危险） |

<div align="center">

![JavaScript](https://img.shields.io/badge/JavaScript-FF00E5?style=for-the-badge&logo=javascript&logoColor=000000)
![TypeScript](https://img.shields.io/badge/TypeScript-9D00FF?style=for-the-badge&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-00F0FF?style=for-the-badge&logo=react&logoColor=000000)
![Vue.js](https://img.shields.io/badge/Vue.js-FF00E5?style=for-the-badge&logo=vuedotjs&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-9D00FF?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-00F0FF?style=for-the-badge&logo=css3&logoColor=000000)
![Node.js](https://img.shields.io/badge/Node.js-FF00E5?style=for-the-badge&logo=node.js&logoColor=white)
![Tailwind](https://img.shields.io/badge/TailwindCSS-9D00FF?style=for-the-badge&logo=tailwindcss&logoColor=white)
![Vite](https://img.shields.io/badge/Vite-00F0FF?style=for-the-badge&logo=vite&logoColor=000000)

</div>

</details>

<details>
<summary><b>$ tail -f achievements.log</b> &nbsp;·&nbsp; 成就与待办</summary>

```diff
+ [已解锁] 第一次让 CSS 居中成功，庆祝了一整晚
+ [已解锁] 凌晨三点修好线上 bug，第二天忘了怎么修的
+ [已解锁] 从 Stack Overflow 复制的代码，跑起来了
+ [已解锁] 给 1 Star 的老项目提了第一个被合并的 PR
- [进行中] 写一份没有 TODO 注释的代码
- [进行中] 彻底搞懂 CSS 的 z-index 到底在想什么
```

</details>

<details>
<summary><b>$ ./scan_repo.sh --stats</b> &nbsp;·&nbsp; 仓库体检报告</summary>

<div align="center">

![Public Repos](https://img.shields.io/github/repo-count/8mc?style=for-the-badge&color=9D00FF&label=PUBLIC%20REPOS)
![Commits per Year](https://img.shields.io/github/commit-activity/y/8mc?style=for-the-badge&color=FF00E5&label=COMMITS%2FY)
![Top Language](https://img.shields.io/github/languages/top/8mc?style=for-the-badge&color=00F0FF&label=TOP%20LANG)
![Last Push](https://img.shields.io/github/last-commit/8mc/8mc?style=for-the-badge&color=9D00FF&label=LAST%20PUSH)

<br/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=8mc&theme=react-dark&hide_border=true&bg_color=0D0221&color=FF00E5&line=9D00FF&point=00F0FF" width="100%"/>

</div>

</details>

<details>
<summary><b>$ sudo contact --me</b> &nbsp;·&nbsp; 联系入口</summary>

<div align="center">

需要 root 权限才能联系到我，不过这里先留个入口：

[![Blog: bad.news](https://img.shields.io/badge/Blog-bad.news-00F0FF?style=for-the-badge&logo=rss&logoColor=000000)](https://bad.news/)
[![GitHub: 8mc](https://img.shields.io/badge/GitHub-9D00FF?style=for-the-badge&logo=github&logoColor=white)](https://github.com/8mc)
[![Open to work](https://img.shields.io/badge/Status-hireable-FF00E5?style=for-the-badge)](https://github.com/8mc)

</div>

</details>

<br/>

<div align="center">

```
> Process finished with exit code 0.
> 彩蛋：如果这份 README 也有 Bug，欢迎直接给我提 PR —— 毕竟我刚给别人提了三个。
```

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:00F0FF,50:9D00FF,100:FF00E5&height=100&section=footer" />

</div>
