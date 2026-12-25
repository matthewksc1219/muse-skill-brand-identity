# 品牌識別設計 Brand Identity

品牌識別設計：由零建立或翻新完整視覺識別，包括 logo 標誌與變體（SVG）、品牌色彩角色、字體、圖案、favicon／App 圖示、社交頭像同品牌指引頁；適用於新程式、頻道同機構定名定圖示時。

## 用途
呢個係一個俾 AI 助手（例如 Muse）用嘅 Skill：將上面嘅工作流程寫成 `SKILL.md`，助手喺相關任務時按流程做，唔使每次重新交代規則。

## 適用場景
- 品牌識別設計：由零建立或翻新完整視覺識別，包括 logo 標誌與變體（SVG）、品牌色彩角色、字體、圖案、favicon／App 圖示、社交頭像同品牌指引頁；適用於新程式、頻道同機構定名定圖示時。
- 需要可重複、可核實、講清限制嘅交付，而唔係即興估算。

## 點裝
1. 將呢個倉庫嘅 `SKILL.md`（同 `skill.yaml`，如有）複製到你助手嘅 custom-skills 目錄下一個新資料夾，例如 `custom-skills/brand_identity/`。
2. 重新載入／重啟助手，確認技能清單搵到呢個技能。
3. 唔需要額外 API Key；如流程涉及第三方服務，會先問你先用。

> 唔同助手平台嘅技能目錄位置可能唔同，請跟返你平台嘅文件；本倉庫唔提供官方安裝指令。

## 點用（例子）
- 「幫我為新 App 定品牌名候選、logo 方向同色彩系統，先查有冇撞名。」
- “Design a logo system with mono and icon-only variants, checked at 16px.”

## 限制同安全邊界
- 採用前查商標、域名、社交用戶名；查唔實標明未正式查冊，唔講「冇撞名」。
- 唔擅自改已公開品牌／倉庫名；唔混用唔同品牌標誌或暗示官方合作。

## 授權
MIT，見 [LICENSE](LICENSE)。內容為原創撰寫；如有借鑑概念來源，已喺 `SKILL.md` 致謝並註明授權，唔複製原文。

---

## English

Build or refresh a complete visual identity: logo and variants (SVG), colour roles, typography, favicon/app icons, social avatars and a one-page brand guide.

**Install:** copy `SKILL.md` (and `skill.yaml` if present) into a new folder under your assistant's custom-skills directory, then reload the assistant. No extra API key is required; third-party services are only used with your explicit choice.

**Use:** ask in your own language, for example: “Design a logo system with mono and icon-only variants, checked at 16px.”

**Limits:** see the Chinese section above — findings only cover what was actually checked, unverified items are labelled, and private data is not uploaded to third parties.

**License:** MIT. Original writing; any concept sources are credited in `SKILL.md`.
