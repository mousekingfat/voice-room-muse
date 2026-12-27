# 球球語音聊天室 🐶

多人語音聊天室，柴犬為主、其他可愛動物一起聊天。用來繞過 Muse app 內訪客麥克風被擋的問題：大家用 Chrome 開連結就能講話。

## 怎麼用

1. 用 **Chrome** 開 GitHub Pages 連結
2. 打暱稱和房間代碼（大家打一樣就進同一間），或按隨機代碼產生
3. 允許麥克風權限
4. 按「複製邀請連結」分享給朋友，他們點開就是同一個房間

## 功能

- WebRTC 點對點語音（mesh，適合 2–6 人）
- PeerJS 免費雲端信令，不用自己架 server
- 講話亮框、靜音開關、文字聊天、進出通知
- 純前端單檔 `index.html`，GitHub Pages 直接上線

## 架構

- 前端：純 HTML/CSS/JS
- 語音：WebRTC mesh，每人跟其他每人各一條連線
- 信令：PeerJS cloud；第一個進房的人註冊房間 host ID，其他人先找 host，host 再把名單給新人，新人逐一連上所有人
- STUN：Google 公開 STUN；嚴格 NAT 環境可能需要 TURN（未包含）

## 開 GitHub Pages

Repo → Settings → Pages → Source 選 `main` 分支根目錄 → Save。幾分鐘後連結生效。
