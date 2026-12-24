# 匿名網路社群 anoni.net

**正體中文** | [English](#english)

我們是關注匿名網路與網路自由的在地社群，把全球的網路隱私議題帶回台灣脈絡。長期推廣 Tor、Tails、OONI 這類開源工具，也用正體中文、簡體中文與英文撰寫文件與新聞導讀。

## 網站與服務

- [社群首頁 anoni.net](https://anoni.net/)：社群介紹、參與方式、專案與自架服務的目錄、活動與社群動態，也放寫給技術讀者的[技術文章](https://anoni.net/articles/)、外部[報告與指引的中譯](https://anoni.net/library/)，以及 [Tor 中繼節點觀測](https://anoni.net/projects/pulse/)、[OONI 觀測涵蓋率](https://anoni.net/projects/asn-coverage/)與每季整理一次的[觀測季報](https://anoni.net/projects/reports/)
- [文件 anoni.net/docs](https://anoni.net/docs/)：個人隱私手冊，從手機、帳號到上網紀錄，整理成可以照著做的步驟，也有各種處境的準備與緊急求救，整站可以存進裝置離線閱讀
- [新聞導讀 anoni.net/news](https://anoni.net/news/)：從科技與開源的角度，導讀國際隱私、匿名網路與網路審查的新聞
- [檔案工作台 anoni.net/gears](https://anoni.net/gears/)：在瀏覽器裡清除中繼資料、遮蔽個資、把錄音轉成逐字稿、加密要交出去的檔案，也替收到的檔案整理查證線索，檔案預設不離開裝置
- [隱私推理遊戲 anoni.net/mystery](https://anoni.net/mystery/)：每個案件是一份委託，從照片、信件、檔案與網站裡找出破綻，有正體中文、简体中文與英文版，也有不需要 JavaScript 的靜態版與可列印的 PDF
- [Vessel vessel.anoni.net](https://vessel.anoni.net/)：社群為身邊的人架設的 VPN，在學校、旅館、出國這些常連不上 VPN 的地方也能放心上網。不需要 email，不用付費，目前以邀請碼分批開放
- [ESP32 工坊 anoni.net/esp32](https://anoni.net/esp32/)：用 ESP32-S3 開發板做的隱私工具。隨身偵測器找出一直跟著你的 AirTag、SmartTag 這類藍牙追蹤器，也能檢查旅館房間的攝影機與會議室裡還開著無線的裝置。用電腦的 Chrome 或 Edge 就能從網頁安裝韌體，裝好之後用手機操作，網站與韌體都有正體中文、简体中文與英文版
- 自架服務：[Send](https://send.anoni.net)（端對端加密的檔案分享）、[CryptPad](https://cryptpad.anoni.net/)、[Etherpad](https://pad.anoni.net/)、[Matrix](https://matrix.anoni.net/)、[SearXNG](https://search.anoni.net/)、[Formbricks](https://form.anoni.net/)（表單與問卷），完整清單與帳號申請見[服務](https://anoni.net/services/)
- 用 [Tor 瀏覽器](https://www.torproject.org/download/)可以連上我們的 [.onion 網站](http://anoninetru5tflukgfaehun7q6khowgmymcff3gtk5oyesqazhmfxtyd.onion/)，網站也有 [IPFS 鏡像](https://ipfs.anoni.net/)

## 專案

| repo | 內容 |
|---|---|
| [www](https://github.com/anoni-net/www) | anoni.net 首頁與社群頁面的原始碼，社群介紹、參與方式、專案與服務的目錄、活動與社群動態，以及技術文章與報告中譯 |
| [docs](https://github.com/anoni-net/docs) | anoni.net/docs 個人隱私手冊的內容與網站原始碼 |
| [news](https://github.com/anoni-net/news) | anoni.net/news 的文章與網站原始碼 |
| [gears](https://github.com/anoni-net/gears) | anoni.net/gears 檔案工作台的原始碼 |
| [privacy-mystery](https://github.com/anoni-net/privacy-mystery) | anoni.net/mystery 隱私推理遊戲的案件與網站原始碼 |
| [vessel](https://github.com/anoni-net/vessel) | Vessel 的入口網站與 VPN 節點的原始碼，節點使用 AmneziaWG 並加上混淆 |
| [esp32](https://github.com/anoni-net/esp32) | ESP32 工坊的韌體與網站原始碼，包含隨身偵測器與示範韌體，發布的韌體都寫著建置它的 commit 與 SHA-256 |
| [pulse](https://github.com/anoni-net/pulse) | Tor 中繼節點觀測（Pulse）的資料收集與 API，每小時收集臺灣與鄰近地區的 Tor 中繼節點資料，社群首頁觀測頁的資料來源 |
| [asn-coverage](https://github.com/anoni-net/asn-coverage) | OONI 觀測涵蓋率（ASN Coverage）的命令列工具，分析 OONI 觀測資料在各網路（ASN）的涵蓋率，找出需要更多測試的盲點 |
| [onionoo-fastapi](https://github.com/anoni-net/onionoo-fastapi) | AI 助理的 Tor 節點查詢（onionoo MCP）背後的服務，Tor Onionoo API 的 OpenAPI 代理與 MCP 伺服器 |
| [ipfs-mirror](https://github.com/anoni-net/ipfs-mirror) | 把社群首頁、文件站、新聞導讀與隱私推理遊戲組成 anoni.net 的 IPFS 鏡像，發布到同一個 IPNS 名稱 |
| [send](https://github.com/anoni-net/send) | 我們在 send.anoni.net 自架的 Send 原始碼 |
| [asian-diceware](https://github.com/anoni-net/asian-diceware) | Diceware 密語字表，混合英文常用字與源自亞洲語言的英文外來語 |
| [citizenlab-test-lists](https://github.com/anoni-net/citizenlab-test-lists) | 社群維護台灣網址檢測清單的 fork |

## 參與

歡迎一起參與文件、新聞導讀、檔案工作台與觀測工具。從哪裡開始見[參與](https://anoni.net/join/)，寫作照[寫作風格規範](https://anoni.net/join/writing-style/)，文件站的檔名、PR 與翻譯流程見[貢獻者百科](https://anoni.net/join/contributor-handbook/)，各 repo 的開發方式見它們的 README。聯絡方式與 PGP 金鑰見[聯絡頁](https://anoni.net/contact/)，也可以[訂閱電子報](https://form.anoni.net/s/cmc9ceju1000dlj017fiathzq)。

---

## English

[正體中文](#匿名網路社群-anoninet) | **English**

We are a community based in Taiwan that cares about anonymity and internet freedom, bringing global internet privacy issues into the Taiwanese context. We have long promoted open-source tools such as Tor, Tails and OONI, and we write documentation and news briefings in Traditional Chinese, Simplified Chinese and English.

### Sites and services

- [Community site at anoni.net](https://anoni.net/en/): who we are, how to take part, our projects and self-hosted services, events and community updates, plus [articles](https://anoni.net/en/articles/) for technical readers, [Tor Relay Watch](https://anoni.net/en/projects/pulse/), [OONI Coverage](https://anoni.net/en/projects/asn-coverage/) and [quarterly reports](https://anoni.net/en/projects/reports/) on what they show
- [Docs at anoni.net/docs](https://anoni.net/docs/en/): a personal privacy handbook with steps you can follow for your phone, accounts and browsing, plus guides for specific situations and emergency help. The whole site can be saved to a device for offline reading
- [News at anoni.net/news](https://anoni.net/news/en/): briefings on international privacy, anonymity and censorship news, written from a technology and open-source angle
- [File Workbench at anoni.net/gears](https://anoni.net/gears/en/): strip metadata, redact personal details, transcribe recordings and encrypt files before you hand them over, and lay out leads to verify in files you receive, with files kept on your device by default
- [Privacy Mysteries at anoni.net/mystery](https://anoni.net/mystery/en/): each case is a request in which you find the leaks in photos, emails, files and websites, in Traditional Chinese, Simplified Chinese and English, with a no-JavaScript edition and a printable PDF
- [Vessel at vessel.anoni.net](https://vessel.anoni.net/en/): a VPN the community runs for the people around it, so you can get online with confidence where VPNs often fail, such as at school, in hotels or abroad. No email address and no fee. Invite codes go out in rounds for now
- [ESP32 Workshop at anoni.net/esp32](https://anoni.net/esp32/en/): privacy tools built on ESP32-S3 development boards. Pocket Detector finds Bluetooth trackers such as AirTags and SmartTags that keep following you, and can also check a hotel room for cameras and a meeting room for devices whose wireless is still on. Install the firmware from the web with Chrome or Edge on a computer, then use it from your phone. The site and the firmware both come in Traditional Chinese, Simplified Chinese and English
- Self-hosted services: [Send](https://send.anoni.net) (end-to-end encrypted file sharing), [CryptPad](https://cryptpad.anoni.net/), [Etherpad](https://pad.anoni.net/), [Matrix](https://matrix.anoni.net/), [SearXNG](https://search.anoni.net/), [Formbricks](https://form.anoni.net/) (forms and surveys); see [services](https://anoni.net/en/services/) for the full list and how to get an account
- Our [.onion site](http://anoninetru5tflukgfaehun7q6khowgmymcff3gtk5oyesqazhmfxtyd.onion/) is reachable with [Tor Browser](https://www.torproject.org/download/), and the sites also have an [IPFS mirror](https://ipfs.anoni.net/)

### Projects

| repo | What it is |
|---|---|
| [www](https://github.com/anoni-net/www) | Source for the anoni.net home and community pages: who we are, how to take part, projects and services, events and community updates, and technical articles |
| [docs](https://github.com/anoni-net/docs) | Content and site source for the personal privacy handbook at anoni.net/docs |
| [news](https://github.com/anoni-net/news) | Articles and site source for anoni.net/news |
| [gears](https://github.com/anoni-net/gears) | Source for the File Workbench at anoni.net/gears |
| [privacy-mystery](https://github.com/anoni-net/privacy-mystery) | Cases and site source for the Privacy Mysteries at anoni.net/mystery |
| [vessel](https://github.com/anoni-net/vessel) | Source for the Vessel portal and its VPN nodes, which run AmneziaWG with obfuscation |
| [esp32](https://github.com/anoni-net/esp32) | Firmware and site source for the ESP32 Workshop, including Pocket Detector and a demo firmware. Every published firmware states the commit it was built from and its SHA-256 |
| [pulse](https://github.com/anoni-net/pulse) | Data collection and API behind Tor Relay Watch (Pulse), collecting Tor relay data for Taiwan and nearby regions every hour for the measurement pages on the community site |
| [asn-coverage](https://github.com/anoni-net/asn-coverage) | The command-line tool behind OONI Coverage (ASN Coverage), measuring how well each network (ASN) is covered by OONI measurements to find the blind spots that need more testing |
| [onionoo-fastapi](https://github.com/anoni-net/onionoo-fastapi) | The service behind Tor relay lookup for AI assistants (onionoo MCP), an OpenAPI proxy and MCP server for the Tor Onionoo API |
| [ipfs-mirror](https://github.com/anoni-net/ipfs-mirror) | Assembles anoni.net's IPFS mirror from the community site, docs, news and mysteries, and publishes it under one IPNS name |
| [send](https://github.com/anoni-net/send) | Source of the Send instance we self-host at send.anoni.net |
| [asian-diceware](https://github.com/anoni-net/asian-diceware) | Diceware passphrase wordlist blending common English words with Asian loanwords |
| [citizenlab-test-lists](https://github.com/anoni-net/citizenlab-test-lists) | Fork where we maintain the Taiwan URL test list |

### Get involved

Contributions to the docs, the news briefings, the File Workbench and the measurement tools are welcome. See [get involved](https://anoni.net/en/join/) for where to start and the [writing style](https://anoni.net/en/join/writing-style/) for how we write. File naming, pull requests and translation on the docs site are in the [contributor handbook](https://anoni.net/en/join/contributor-handbook/), and each repository's README covers its own development. Contact details and our PGP key are on the [contact page](https://anoni.net/en/contact/), and you can [subscribe to our newsletter](https://form.anoni.net/s/cmc9ceju1000dlj017fiathzq).
