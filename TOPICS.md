# GitHub 仓库发布配置（Topics + Description）

发布 `signaltowers/airport-recommendations-2026` 时，把下面内容填进仓库设置。
Topics 用于 GitHub 站内检索与「Explore topics」曝光；Description 影响搜索片段与分享卡片。

---

## 📇 建议 Repo Description（About 一句话，≤ 350 字符）

> 📡 机场推荐 2026 · 科学上网机场评测榜｜38 家机场按 IEPL 专线 / 中转 / 直连、Trojan · VLESS · Reality · Hysteria2 协议、Netflix / ChatGPT / Emby 解锁与价格横向对比，30 秒选对机场。老司机实测、持续更新，完整评测见 555736.xyz。

**备选（更短）**：

> 2026 机场推荐与评测榜：38 家科学上网机场横向对比（专线/中转/直连、Clash/V2Ray/Trojan、Netflix/ChatGPT/Emby 解锁、价格），一表选对。

---

## 🌐 Website 字段

发布时把仓库设置里的 **Website** 填为：

```
https://555736.xyz
```

---

## 🏷️ 建议 Topics（GitHub 最多 20 个，全小写、用连字符）

英文（利于国际检索）：

```
airport
vpn
proxy
clash
v2ray
trojan
shadowsocks
vless
reality
hysteria2
netflix
chatgpt
emby
subscription
proxy-list
```

中文 / 场景（利于中文用户检索）：

```
机场推荐
机场评测
科学上网
翻墙
机场
```

> 说明：GitHub topic 允许中文，但对纯英文检索更友好，建议**英文优先占位**，中文补足场景词。若超过 20 个上限，优先保留：`airport` `vpn` `proxy` `clash` `v2ray` `trojan` `shadowsocks` `netflix` `chatgpt` `机场推荐` `机场评测` `科学上网` `机场`。

---

## ✅ 发布前自检

- [ ] Description 与 Website 已填（Website = https://555736.xyz）
- [ ] Topics 已添加（至少 10 个）
- [ ] README 首屏徽章中的 `signaltowers/airport-recommendations-2026` 与实际仓库路径一致
- [ ] README 内所有机场链接指向 `https://555736.xyz/<slug>/`
- [ ] 无旧品牌字样残留（自检命令见下）

```bash
# 期望零命中（README/TOPICS/LICENSE 内不应出现旧品牌）
grep -rniE "airrem|领航|air-rem|555735|花渡" . --exclude-dir=.git
```
