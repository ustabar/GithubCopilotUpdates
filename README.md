<div align="center">

# GitHub Copilot Updates — The Agentic Engineering Shift

**Announced at GitHub Universe 2026 → innovations released afterward**

`15 innovations` · `2 release waves` · `Demo flows` · `October 28 — November 18, 2026`

[English](#-english) · [Türkçe](#-türkçe)

📄 **Presentation:** [GitHub-Copilot-Webinar-2026-New-Features-PRO-EN.pdf](./GitHub-Copilot-Webinar-2026-New-Features-PRO-EN.pdf)

</div>

---

## 🇬🇧 English

### About this repository

This repository contains the webinar deck **"GitHub Copilot — The Agentic Engineering Shift"**. It covers the GitHub Copilot innovations announced at **GitHub Universe (October 28, 2026)** and the features released in the weeks that followed (**November 6–18, 2026**).

The main message is simple: **GitHub Copilot is no longer just a coding assistant.** It is becoming an engineering system that coordinates tasks, continues across surfaces, measures outcomes and operates with human control.

### Two waves, one transformation

The first wave introduced new agent capabilities. The second wave made them operational, measurable and enterprise-ready.

| | Wave 1 — Universe (Oct 28) | Wave 2 — Since Universe (Nov 6–18) |
|---|---|---|
| **Theme** | Agentic capability expansion | Operationalization & control |
| **Focus** | Coordinate · Create · Operate · Remember | Observe · Evaluate · Integrate · Govern |
| **Topics** | Copilot Projects, Create Images, Computer Use, Copilot Fusion, Copilot Automations, Connected Cloud Sessions, Memory & Dreaming, Code Review & Agent Merge, Security Extension | Browser Use, Copilot App Integrations, Adaptive Code Review, Copilot Evals, Enterprise Visibility, Model Updates |

### 🔵 Wave 1 — Announced at Universe (October 28, 2026)

| # | Innovation | Status | What it does |
|---|---|---|---|
| 01 | **Copilot Projects** | Public preview | Takes one goal and the right context, coordinates work across multiple repositories and brings proposed changes back for review. |
| 02 | **Create Images using Copilot** | New capability | Generates developer-experience visuals from natural language for READMEs, presentations and architecture stories. |
| 03 | **Computer Use** | Agentic UI | Takes goal-driven actions across browser and application interfaces, with a user approval point. |
| 04 | **Copilot Fusion** | Generally available | Selects models by task from a single entry point and can run Single, Cascade or Critique workflows. |
| 05 | **Copilot Automations** | Controlled workflows | Runs repository-owned agent workflows on schedules, repository events or API triggers, within credit limits. |
| 06 | **Connected Cloud Sessions** | Generally available | Lets a task started in one surface continue in the app, web, mobile, CLI or VS Code. |
| 07 | **Memory & Dreaming** | GA + preview | Memory carries user and repository context across sessions; Dreaming curates it and proposes improvements. |
| 08 | **Code Review & Agent Merge** | Max preview + GA | Lite, Balanced and Max review depth; Agent Merge watches selected PR blockers and proposes fixes. |
| 09 | **Security Extension** | Public preview | Brings code-scanning alerts into the Copilot app with explain, fix and review actions in one flow. |

### 🟢 Wave 2 — Since Universe (November 6–18, 2026)

| # | Innovation | Status | What it does |
|---|---|---|---|
| 10 | **Browser Use** | Public preview | Gives Copilot controlled interaction with a real browser for testing, debugging and verification. |
| 11 | **Copilot App Integrations** | Azure DevOps preview · GHES GA | Brings pull request and build context from Azure DevOps into the Copilot app; GitHub Enterprise Server support is GA. |
| 12 | **Adaptive Code Review** | Adaptive effort | Matches review effort to pull request risk and adds secret detection and wider repository context. |
| 13 | **Copilot Evals** | Public preview | Tests skills, agents and MCP tools with repeatable scenarios to catch regressions. |
| 14 | **Enterprise Visibility** | Agent 365 integration | Streams Copilot audit and session data into Microsoft Agent 365 for usage, cost, model and risk visibility. |
| 15 | **Model Updates** | New models + deprecations | Adds GPT-6.2 Astra & Sol, MAI Code 2 & MAI Code 2 Flash and Gemini 4 Neon; plan ahead of December deprecations. |

> Feature status reflects the time of the webinar (December 2026). Preview features may change; check the official GitHub changelog before use.

### 🎬 Demo flows

Each topic in the deck has a three-step demo flow. Highlights:

| Demo | Steps | Success signal |
|---|---|---|
| **Computer Use** | Prompt → find the tagged expense and fill the form → request approval | A completed expense report ready for review |
| **Copilot Automations** | Trigger (schedule / event / API) → MCP tools + permissions + credit limit → change proposal | Weekly dependency scan and draft update PR |
| **Connected Cloud Sessions** | Start a cloud task on web or app → open it in CLI or VS Code → continue | Monitor on mobile, review on desktop |
| **Memory & Dreaming** | "Remember to start my PR descriptions with a TL;DR" → reuse across repos → Dreaming proposes a skill | Every PR description starts with a TL;DR |
| **Code Review & Agent Merge** | Compare Lite / Balanced / Max → Agent Merge watches a blocker → decide on the fix | Blocker cleared before merge |
| **Security Extension** | `copilot plugin install github-security@awesome-copilot` → `/security-review` → triage | Security review with remediation guidance |
| **Browser Use** | VS Code setting `chat.agentHost.browserUse.enabled` → `/plugin enable browser-use` → `/browser-use:doctor` | Open GitHub and inspect the target workflow |
| **Copilot App Integrations** | "Check this Azure DevOps PR's failing build and fix the retry test" → PR → CI log → failed test → fix | A review-ready retry fix |
| **Adaptive Code Review** | Small PR: fast baseline check → high-risk PR: cross-repo and secret signals | Deeper review for a critical auth change |
| **Copilot Evals** | Install the GitHub Copilot Evals extension → `/eval` in Copilot Chat → assert behavior | Correct parameters and result for an MCP tool call |
| **Enterprise Visibility** | Enterprise audit log settings → Agent 365 as destination → Purview, Defender and Business Analytics views | Organization-wide usage, cost, model and risk signals |

### 💡 Key takeaway — Build · Route · Operate · Govern

- **Build:** Copilot plans and coordinates work across repositories (Projects, Automations).
- **Route:** The right model for each task (Fusion, Model Updates).
- **Operate:** Work continues across surfaces and the browser (Connected Sessions, Computer & Browser Use).
- **Govern:** Quality and activity become measurable (Evals, Adaptive Code Review, Enterprise Visibility).

**The agentic engineering shift is already underway.**

### 📚 Official sources

- GitHub Changelog — Copilot app Universe releases, Copilot Fusion, Connected Copilot cloud experience, Code review, Security extension, Browser Use, Ignite releases, Adaptive code review, GPT-6.2: <https://github.blog/changelog/>
- GitHub Docs — About Copilot Automations, Copilot Memory: <https://docs.github.com/en/copilot>
- Copilot Evals extension: <https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-evals>
- Microsoft Agent 365 — GitHub Copilot business analytics: <https://learn.microsoft.com/en-us/a365-business-analytics/services/github-copilot>

---

## 🇹🇷 Türkçe

### Bu repo hakkında

Bu repo, **"GitHub Copilot — The Agentic Engineering Shift"** başlıklı webinar sunumunu içerir. Sunum, **GitHub Universe'te (28 Ekim 2026)** duyurulan GitHub Copilot yeniliklerini ve sonraki haftalarda (**6–18 Kasım 2026**) yayımlanan özellikleri ele alır.

Ana mesaj net: **GitHub Copilot artık yalnızca bir kodlama asistanı değil.** Görevleri koordine eden, farklı ortamlarda kaldığı yerden devam eden, sonuçları ölçen ve insan kontrolüyle çalışan bir mühendislik sistemine dönüşüyor.

### İki dalga, tek dönüşüm

İlk dalga yeni ajan yeteneklerini getirdi. İkinci dalga bu yetenekleri operasyonel, ölçülebilir ve kurumsal kullanıma hazır hâle getirdi.

| | 1. Dalga — Universe (28 Ekim) | 2. Dalga — Universe sonrası (6–18 Kasım) |
|---|---|---|
| **Tema** | Ajan yeteneklerinin genişlemesi | Operasyonelleşme ve kontrol |
| **Odak** | Koordine et · Üret · Çalıştır · Hatırla | Gözlemle · Değerlendir · Entegre et · Yönet |
| **Başlıklar** | Copilot Projects, Create Images, Computer Use, Copilot Fusion, Copilot Automations, Connected Cloud Sessions, Memory & Dreaming, Code Review & Agent Merge, Security Extension | Browser Use, Copilot App Integrations, Adaptive Code Review, Copilot Evals, Enterprise Visibility, Model Updates |

### 🔵 1. Dalga — Universe'te duyurulanlar (28 Ekim 2026)

| # | Yenilik | Durum | Ne yapar? |
|---|---|---|---|
| 01 | **Copilot Projects** | Genel önizleme | Tek bir hedef ve doğru bağlamla birden çok repoda işi koordine eder, önerilen değişiklikleri incelemeye sunar. |
| 02 | **Create Images using Copilot** | Yeni yetenek | Doğal dilden README, sunum ve mimari anlatımlar için görseller üretir. |
| 03 | **Computer Use** | Ajan tabanlı arayüz | Tarayıcı ve uygulama arayüzlerinde hedef odaklı işlemler yapar; kullanıcı onay noktası korunur. |
| 04 | **Copilot Fusion** | Genel kullanımda | Tek giriş noktasından göreve göre model seçer; Single, Cascade veya Critique akışları çalıştırabilir. |
| 05 | **Copilot Automations** | Kontrollü iş akışları | Repoya ait ajan iş akışlarını zamanlama, repo olayı veya API tetikleyicisiyle, kredi limitleri içinde çalıştırır. |
| 06 | **Connected Cloud Sessions** | Genel kullanımda | Bir ortamda başlayan görev uygulama, web, mobil, CLI veya VS Code'da kaldığı yerden devam eder. |
| 07 | **Memory & Dreaming** | GA + önizleme | Memory kullanıcı ve repo bağlamını oturumlar arasında taşır; Dreaming bu bilgiyi düzenleyip iyileştirme önerir. |
| 08 | **Code Review & Agent Merge** | Max önizleme + GA | Lite, Balanced ve Max inceleme derinliği; Agent Merge seçilen PR engellerini izler ve düzeltme önerir. |
| 09 | **Security Extension** | Genel önizleme | Kod tarama uyarılarını Copilot uygulamasına getirir; açıklama, düzeltme ve inceleme tek akışta. |

### 🟢 2. Dalga — Universe sonrası (6–18 Kasım 2026)

| # | Yenilik | Durum | Ne yapar? |
|---|---|---|---|
| 10 | **Browser Use** | Genel önizleme | Copilot'a test, hata ayıklama ve doğrulama için gerçek tarayıcıyla kontrollü etkileşim sağlar. |
| 11 | **Copilot App Integrations** | Azure DevOps önizleme · GHES GA | Azure DevOps PR ve build bağlamını Copilot uygulamasına getirir; GitHub Enterprise Server desteği genel kullanımda. |
| 12 | **Adaptive Code Review** | Uyarlanabilir efor | İnceleme eforunu PR riskine göre ayarlar; gizli bilgi (secret) tespiti ve daha geniş repo bağlamı ekler. |
| 13 | **Copilot Evals** | Genel önizleme | Skill, ajan ve MCP araçlarını tekrarlanabilir senaryolarla test ederek gerilemeleri yakalar. |
| 14 | **Enterprise Visibility** | Agent 365 entegrasyonu | Copilot denetim ve oturum verilerini Microsoft Agent 365'e aktarır; kullanım, maliyet, model ve risk görünürlüğü sağlar. |
| 15 | **Model Updates** | Yeni modeller + kullanımdan kaldırmalar | GPT-6.2 Astra & Sol, MAI Code 2 & MAI Code 2 Flash ve Gemini 4 Neon eklendi; Aralık'taki kaldırmalara göre plan yapın. |

> Özellik durumları webinar tarihini (Aralık 2026) yansıtır. Önizlemedeki özellikler değişebilir; kullanmadan önce resmî GitHub changelog'unu kontrol edin.

### 🎬 Demo akışları

Sunumdaki her başlık üç adımlı bir demo akışı içerir. Öne çıkanlar:

| Demo | Adımlar | Başarı göstergesi |
|---|---|---|
| **Computer Use** | Prompt → etiketli masrafı bul ve formu doldur → onay iste | İncelemeye hazır masraf raporu |
| **Copilot Automations** | Tetikleyici (zamanlama / olay / API) → MCP araçları + izinler + kredi limiti → değişiklik önerisi | Haftalık bağımlılık taraması ve taslak güncelleme PR'ı |
| **Connected Cloud Sessions** | Web veya uygulamada bulut görevi başlat → CLI veya VS Code'da aç → devam et | Mobilde izle, masaüstünde incele |
| **Memory & Dreaming** | "PR açıklamalarıma TL;DR ile başlamayı hatırla" → farklı repolarda kullan → Dreaming skill önerir | Her PR açıklaması TL;DR ile başlar |
| **Code Review & Agent Merge** | Lite / Balanced / Max karşılaştır → Agent Merge engeli izler → düzeltmeye karar ver | Merge öncesi engel giderildi |
| **Security Extension** | `copilot plugin install github-security@awesome-copilot` → `/security-review` → önceliklendir | Düzeltme önerileriyle güvenlik incelemesi |
| **Browser Use** | VS Code ayarı `chat.agentHost.browserUse.enabled` → `/plugin enable browser-use` → `/browser-use:doctor` | GitHub'ı aç ve hedef iş akışını incele |
| **Copilot App Integrations** | "Bu Azure DevOps PR'ının başarısız build'ini kontrol et ve retry testini düzelt" → PR → CI log → hatalı test → düzeltme | İncelemeye hazır retry düzeltmesi |
| **Adaptive Code Review** | Küçük PR: hızlı temel kontrol → yüksek riskli PR: repolar arası ve secret sinyalleri | Kritik kimlik doğrulama değişikliği için derin inceleme |
| **Copilot Evals** | GitHub Copilot Evals eklentisini kur → Copilot Chat'te `/eval` → davranışı doğrula | MCP araç çağrısı için doğru parametre ve sonuç |
| **Enterprise Visibility** | Enterprise audit log ayarları → hedef olarak Agent 365 → Purview, Defender ve Business Analytics görünümleri | Kurum genelinde kullanım, maliyet, model ve risk sinyalleri |

### 💡 Ana çıkarım — Build · Route · Operate · Govern

- **Build (Üret):** Copilot işi planlar ve repolar arasında koordine eder (Projects, Automations).
- **Route (Yönlendir):** Her göreve doğru model (Fusion, Model Updates).
- **Operate (Çalıştır):** İş ortamlar ve tarayıcı arasında devam eder (Connected Sessions, Computer & Browser Use).
- **Govern (Yönet):** Kalite ve ajan aktivitesi ölçülebilir hâle gelir (Evals, Adaptive Code Review, Enterprise Visibility).

**Ajan tabanlı mühendislik dönüşümü çoktan başladı.**

### 📚 Resmî kaynaklar

- GitHub Changelog — Copilot app Universe sürümleri, Copilot Fusion, Connected Copilot cloud experience, Code review, Security extension, Browser Use, Ignite sürümleri, Adaptive code review, GPT-6.2: <https://github.blog/changelog/>
- GitHub Docs — Copilot Automations, Copilot Memory: <https://docs.github.com/en/copilot>
- Copilot Evals eklentisi: <https://marketplace.visualstudio.com/items?itemName=GitHub.copilot-evals>
- Microsoft Agent 365 — GitHub Copilot iş analitiği: <https://learn.microsoft.com/en-us/a365-business-analytics/services/github-copilot>

---

<div align="center">

**Barış Usta** · Senior Cloud Solution Architect · SfMC Global Delivery
GitHub: [@ustabar](https://github.com/ustabar)

#GitHubCopilot #AgenticAI #GitHubUniverse #DevSecOps #AIGovernance

</div>
