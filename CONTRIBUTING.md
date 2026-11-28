# 參與貢獻 | Contributing

**正體中文** | [English](#english)

歡迎一起參與匿名網路社群 anoni.net 的文件、新聞導讀、遊戲與工具。這份說明適用於 anoni-net 組織底下沒有自己 `CONTRIBUTING.md` 的 repo，repo 有自己的說明時以那一份為準。

## 各專案的入口

- **[文件站](https://anoni.net/docs/)**：見 docs repo 的 [CONTRIBUTING.md](https://github.com/anoni-net/docs/blob/main/CONTRIBUTING.md)，翻譯認領、內容提案、來源建議與文件錯誤都有對應的 issue 表單
- **[新聞導讀](https://anoni.net/news/)**：見 news repo 的 [README](https://github.com/anoni-net/news/blob/main/README.md)，寫稿流程在 [AGENTS.md](https://github.com/anoni-net/news/blob/main/AGENTS.md)
- **[社群首頁](https://anoni.net/)**：見 www repo 的 [README](https://github.com/anoni-net/www/blob/main/README.md)，頁面是 `pages/` 底下的 Markdown，技術文章在 `pages/<語系>/articles/`
- **[檔案工作台](https://anoni.net/gears/)**：見 gears repo 的 [README](https://github.com/anoni-net/gears/blob/main/README.md)，設計與測試方式在 [AGENTS.md](https://github.com/anoni-net/gears/blob/main/AGENTS.md)。想要的功能也可以在工作台的「建議與回饋」留言
- **[隱私推理遊戲](https://anoni.net/mystery/)**：見 privacy-mystery repo 的 [README](https://github.com/anoni-net/privacy-mystery/blob/main/README.md)，issue 與 PR 不寫案件的解答
- **[Vessel](https://vessel.anoni.net/)**：見 vessel repo 的 [README](https://github.com/anoni-net/vessel/blob/main/README.md)，入口網站與節點的開發、部署方式在 [AGENTS.md](https://github.com/anoni-net/vessel/blob/main/AGENTS.md)。連不上或有建議時，也可以用 Vessel 的[意見回覆](https://vessel.anoni.net/feedback/)
- **[ESP32 工坊](https://anoni.net/esp32/)**：見 esp32 repo 的 [README](https://github.com/anoni-net/esp32/blob/main/README.md)，韌體的測試、發布流程與處理路人裝置資料的規則在 [AGENTS.md](https://github.com/anoni-net/esp32/blob/main/AGENTS.md)。issue 與 PR 不貼實測的記錄，裡面有路人裝置的位址
- **觀測工具**：[Tor 中繼節點觀測（Pulse）](https://github.com/anoni-net/pulse)與 [OONI 觀測涵蓋率（ASN Coverage）](https://github.com/anoni-net/asn-coverage)的開發方式、套件升級與部署，寫在各自的 README 與 `AGENTS.md`
- **其他 repo**：先讀各自的 README，再開 issue 說明想改什麼

文字照社群首頁的[寫作風格規範](https://anoni.net/join/writing-style/)寫，三個網站與各 repo 的說明文件共用這一份。文件站的檔名、PR 流程、翻譯，以及用 AI 協作工具時的做法，見[貢獻者百科](https://anoni.net/docs/community/contributor-handbook/)。

## 流程

1. 先搜尋有沒有相關的 issue，沒有就開一個，說明要改什麼、為什麼
2. Fork repo，從預設分支開新的分支，只改跟主題相關的檔案
3. 開 PR 並連回 issue。改動比較大時，可以先開 Draft PR 收集意見
4. CI 的檢查通過、維護者審查之後合併

## 授權與行為準則

貢獻的內容依該 repo 的授權釋出，見各 repo 的 LICENSE 與 README 的授權說明。參與社群時請遵守[行為準則](https://github.com/anoni-net/docs/blob/main/CODE_OF_CONDUCT.md)。

## 安全與隱私

發現安全漏洞時不要開公開的 issue，照組織的 [SECURITY.md](https://github.com/anoni-net/.github/blob/main/SECURITY.md) 私下回報，repo 有自己的 SECURITY.md 時以那一份為準。內容涉及受害者、個人資料或未公開的研究時，先看[上傳機敏資訊流程](https://anoni.net/join/upload-sensitive/)。

## 聯絡

日常討論在 Matrix，帳號與使用方式見[社群自架服務](https://anoni.net/services/)。不方便公開討論的事項，寄信到 whisper@anoni.net（PGP 金鑰見[聯絡頁](https://anoni.net/contact/)）。

---

## English

[正體中文](#參與貢獻--contributing) | **English**

Contributions to the anoni.net docs, news briefings, games and tools are welcome. This guide applies to repositories in the anoni-net organisation that do not have their own `CONTRIBUTING.md`. Where a repository has one, that one applies.

### Where to start

- **[Docs](https://anoni.net/docs/en/)**: see [CONTRIBUTING.md](https://github.com/anoni-net/docs/blob/main/CONTRIBUTING.md) in the docs repository, which has issue forms for claiming translations, proposing content, suggesting sources and reporting errors
- **[News briefings](https://anoni.net/news/en/)**: see the [README](https://github.com/anoni-net/news/blob/main/README.md) in the news repository, with the writing workflow in [AGENTS.md](https://github.com/anoni-net/news/blob/main/AGENTS.md)
- **[Community site](https://anoni.net/en/)**: see the [README](https://github.com/anoni-net/www/blob/main/README.md) in the www repository; pages are Markdown files under `pages/`, with articles in `pages/<locale>/articles/`
- **[File Workbench](https://anoni.net/gears/en/)**: see the [README](https://github.com/anoni-net/gears/blob/main/README.md) in the gears repository, with design and testing notes in [AGENTS.md](https://github.com/anoni-net/gears/blob/main/AGENTS.md). Feature requests are also welcome through "Suggestions & feedback" in the workbench
- **[Privacy Mysteries](https://anoni.net/mystery/en/)**: see the [README](https://github.com/anoni-net/privacy-mystery/blob/main/README.md) in the privacy-mystery repository; please keep case solutions out of issues and pull requests
- **[Vessel](https://vessel.anoni.net/en/)**: see the [README](https://github.com/anoni-net/vessel/blob/main/README.md) in the vessel repository, with development and deployment notes for the portal and nodes in [AGENTS.md](https://github.com/anoni-net/vessel/blob/main/AGENTS.md). If you can't connect or have a suggestion, you can also use [feedback](https://vessel.anoni.net/en/feedback/) on the site
- **[ESP32 Workshop](https://anoni.net/esp32/)**: see the [README](https://github.com/anoni-net/esp32/blob/main/README.md) in the esp32 repository, with testing, the firmware release process and the rules for handling data about passers-by's devices in [AGENTS.md](https://github.com/anoni-net/esp32/blob/main/AGENTS.md) (in Chinese). Please keep logs from real-world testing out of issues and pull requests, since they contain the addresses of other people's devices
- **Measurement tools**: development, dependency upgrades and deployment for [Tor Relay Watch (Pulse)](https://github.com/anoni-net/pulse) and [OONI Coverage (ASN Coverage)](https://github.com/anoni-net/asn-coverage) are covered in each repository's README and `AGENTS.md`
- **Other repositories**: read the README first, then open an issue describing what you would like to change

Write to the [writing style](https://anoni.net/en/join/writing-style/) on the community site, which the three sites and every repository's documentation share. File naming, the pull request process, translation and the use of AI tools on the docs site are in the [contributor handbook](https://anoni.net/docs/en/community/contributor-handbook/).

### Workflow

1. Search for a related issue, or open one explaining what you want to change and why
2. Fork the repository, branch from the default branch, and keep changes to the topic at hand
3. Open a pull request linked to the issue. For larger changes, a draft pull request is a good way to gather feedback early
4. Changes are merged once CI passes and a maintainer has reviewed them

### Licence and code of conduct

Contributions are released under the licence of the repository they go into; see each repository's LICENSE and the licence notes in its README. Please follow our [code of conduct](https://github.com/anoni-net/docs/blob/main/CODE_OF_CONDUCT.md) when taking part.

### Security and privacy

Do not open public issues about security vulnerabilities. Report them privately as described in the organisation's [SECURITY.md](https://github.com/anoni-net/.github/blob/main/SECURITY.md), or the repository's own SECURITY.md where it has one. If your contribution involves victims, personal data or unpublished research, see our [process for sharing sensitive material](https://anoni.net/en/join/upload-sensitive/) first.

### Contact

Day-to-day discussion happens on Matrix; see [our self-hosted services](https://anoni.net/en/services/) for accounts and usage. For matters not suited to public discussion, email whisper@anoni.net (PGP key on the [contact page](https://anoni.net/en/contact/)).
