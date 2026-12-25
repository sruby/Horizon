---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 46 条内容中筛选出 3 条重要资讯。

---

**科技新闻**
1. [Arm Hackintosh 引入 AMD RDNA3 Metal 驱动](#item-tech-news-1) ⭐️ 8.0/10
2. [荷兰法院责令 Meta 停售智能眼镜](#item-tech-news-2) ⭐️ 8.0/10
3. [上游 anacron 2.3-46 至 2.3-53 曝出后门](#item-tech-news-3) ⭐️ 8.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Arm Hackintosh 引入 AMD RDNA3 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 8.0/10

Jeff Geerling 展示了一个 Arm 架构 Hackintosh 项目，为 AMD RDNA3 GPU 提供 Metal 图形驱动支持。它面向需要在非 Apple Arm 硬件上使用 AMD 独显的开发者和发烧友；文章记录的是技术项目，而非面向一般用户的正式平台支持。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** 这项工作的难点不只在于让非 Apple Arm 电脑启动 macOS，还在于为 AMD 独显补上 macOS 所需的 Metal 图形路径。Geerling 在采用 Ampere Altra Max 的 System76 Thelio Astra 上编写了名为 Windfall 的原生 Arm Metal 驱动，演示环境为 macOS 27，图形硬件则是 AMD RDNA3 GPU。

**「实际影响」** 结果是该 Thelio Astra 可在原生 Arm 的 macOS 27 环境中通过 Windfall 使用 AMD RDNA3 独显加速，为非 Apple Arm 工作站提供了可实际运行的图形路径。实际兼容范围仍有限：报道称 Polaris 只是理论支持、部分 RDNA3 卡才在实践中可用，因此现阶段不能把它当成经过全面验证、适用于所有 AMD GPU 的通用 macOS 驱动。

**「社区讨论」** steelbrain 指出 Metal 实现复杂且缺少面向驱动开发者的规范，并建议用其 metal2vulkan 一致性测试套件检验 Windfall，这是评论中最具体的验证建议。georgeburdell 则认为这类方案与多数用户需求相反，因为 Apple 硬件仍是同类中最佳、问题更多在操作系统；另有参与者表示，原本以为 M1 与 Intel 支持终止后 Hackintosh 会消亡，如今看到它仍在延续，但成本可能更高。

<details><summary>参考链接</summary>
<ul>
<li>An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs - Jeff Geerling</li>
<li>Arm-Based Hackintosh Achieves GPU Acceleration via Custom AMD Metal Driver — TechNewsReel</li>
<li>An Arm Hackintosh with a Metal driver for AMD RDNA3 GPUs - Jeff Geerling</li>
<li>126 cores and AMD RDNA3 Metal driver push Arm Hackintosh past M4 Pro | LavX News</li>
<li>Developer boots macOS natively on non-Apple Arm systems with custom Metal driver</li>

</ul>
</details>

**标签**: `#Arm systems`, `#AMD RDNA3`, `#Metal`, `#GPU drivers`, `#Hackintosh`

---

<a id="item-tech-news-2"></a>
### [荷兰法院责令 Meta 停售智能眼镜](https://www.reuters.com/world/dutch-court-orders-meta-halt-sales-smart-glasses-netherlands-2026-12-24/) ⭐️ 8.0/10

荷兰法院已命令 Meta 停止在荷兰销售智能眼镜，直接影响 Meta 在当地的市场供应。案件的核心问题是，路人可能在不知情的情况下被这类眼镜的摄像头录制。公开报道明确的是销售禁令，尚未说明已售设备能否继续持有、佩戴或使用。

hackernews · jacquesm · 12月24日 11:23 · [社区讨论](https://news.ycombinator.com/item?id=51036098)

**「隐私风险与命令范围」** 理解本案需要区分设备风险与法院命令：眼镜摄像头的隐私风险在于路人可能不知情地被拍摄，而目前确认的命令只针对 Meta 在荷兰继续销售这些设备。报道未说明该禁令是否延伸到既有设备的持有、佩戴、录制或合法使用场景。

**「荷兰市场须停止销售」** 法院要求 Meta 立即停止在荷兰销售智能眼镜，Meta 及其荷兰销售渠道因此需要停止面向当地消费者销售和投放这些设备。法院指出，眼镜的隐蔽设计和效果不佳的录制指示灯会让人更容易在不知情下被拍摄，并将风险描述为“大规模、结构性”的隐私侵害。相关企业应进一步确认禁令是否覆盖库存、线上转售和已售设备；现有报道仅明确销售被叫停，不能据此断言佩戴或使用本身也被禁止。

**「差别化执法之争」** 评论者 jjallen 认为，如果 Meta 眼镜因在公共空间拍摄而受罚 ubiquitous CCTV 和随身手机摄像头也应受到同等限制；aenis 则援引荷兰刑法第 139a–b 条和第 441b 条，主张秘密拍摄陌生人以及未经同意公开影像可能产生刑事责任和民事责任。rapnie 还指出诉讼涉及 Luxottica 和 Ray-Ban，并批评报道过度聚焦 Meta；这些都是评论者的法律解读或观点，并非法院已经确认的结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/24/netherlands-dutch-court-bans-meta-smart-glasses-sales-privacy-concerns">Dutch court bans sale of Meta smart glasses over personal privacy ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/24/dutch-court-meta-halt-sales-smart-glasses-netherlands.html">Dutch court orders Meta to halt sales of smart glasses in Netherlands</a></li>
<li><a href="https://www.straitstimes.com/world/europe/dutch-court-orders-meta-to-halt-sales-of-smart-glasses-in-the-netherlands">Meta ordered to halt sales of smart glasses in the Netherlands</a></li>

</ul>
</details>

**标签**: `#smart glasses`, `#AI hardware`, `#privacy`, `#technology regulation`, `#wearable computing`

---

<a id="item-tech-news-3"></a>
### [上游 anacron 2.3-46 至 2.3-53 曝出后门](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

研究人员披露，上游 anacron 2.3-46 至 2.3-53 含有后门，Ubuntu 26.10 与 Kali 的相关软件包被报告为受影响。当前 Debian stable 所用版本早于该范围，因而未被报告受影响。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「后门来源与触发机制」** Google Security 在审计 Debian 软件包时发现了这段代码，报道将其追溯至 2025 年 12 月的一次上游提交；Debian unstable 中的修复版本为 2.3-53.1。利用后门的前提是能在 \`/tmp\` 中创建一个 4KB 且 SHA-256 匹配特定值的文件，匹配内容随后会由 anacron 以 root 身份执行。

**「管理员应核对实际版本」** 运维人员不应只按发行版名称判断是否受影响：Debian 12、Debian 13 和 Ubuntu 26.04 被报道为不受影响，但测试仓库或由其构建的镜像可能安装不同版本。管理员应运行 \`dpkg -l anacron\` 检查实际安装版本，再决定是否需要处置。

**「审查动机与排查方法」** 评论者 eikenberry 质疑为何一个长期稳定、缺少明显收益的包会接受如此大的改动，aphysically 则怀疑投入社工成本后只做本地提权是否合理；这些是评论者对动机和审查流程的推测，并非已确认事实。shmulc 报告在虚拟机中测试时，anacron 会给 \`/tmp\` 载荷加入邮件头，把文件从 4096 字节增至约 4300 字节，并建议按固定 \`Message-ID\` 内容筛查，同时提醒载荷若已删除便无法查到。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-159651/">CVE-2026-159651: itzur Anacron: anacron 2.3-46 through 2.3-53 ...</a></li>
<li><a href="https://hol.org/blog/debian-anacron-backdoor">Debian anacron backdoor in 2.3-46 to 2.3-53 runs payloads as root</a></li>
<li><a href="https://pithwire.com/en/articles/backdoor-in-upstream-anacron-since-dec-2025/">Backdoor Found in anacron Since Dec 2025 | PithWire</a></li>
<li><a href="https://berryheberg.com/blog/anacron-backdoor-debian-ubuntu-26-10">Anacron: a backdoor hidden in Debian for a year, Ubuntu 26.10 ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Linux`, `#anacron`, `#backdoor`

---
{% endraw %}
