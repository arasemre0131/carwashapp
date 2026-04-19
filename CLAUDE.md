# design-claude — Proje Hafızası

Yeni Claude Code session'ı bu dosyayı **otomatik okur**. Önceki session'dan
devrettiğim tam bağlam burada. Başka dosya okumaya başlamadan önce bu dosyayı
ve `ARASTIRMA.md`'yi baştan sona oku.

---

## 1. Bu Proje Nedir

`design-claude` = Armut tarzı (servis marketplace) siteler geliştirirken
kullanılacak, **AI-consumable teknoloji kataloğu**. Sahibi: `arasemre0131`.

### Akış
```
müşteri ile iletişim  →  user proje özelliklerini tanımlar  →
Claude Code katalogu sorgular  →  uygun teknoloji + animasyon + geçiş seçer  →
user'a seçimi sunar  →  onay sonrası implementasyon otomatik üretilir
```

### Katalog'un Asıl Kullanıcısı (Soru 3 kararı — Varyant D)
- **Primary:** Claude Code (veri + MCP üzerinden query)
- **Secondary:** user (sadece Claude'un seçimini onaylar, katalogda gezinmez)
- **Tertiary / opsiyonel Faz 2:** user merak ederse discovery UI'da gezebilir

**Sonuç:** 800 item'ı aynı anda render etmeyeceğiz. Sadece Claude'un proje başına
seçtiği 5–10 item live preview'e gelir.

---

## 2. Konuşma Tarihçesi — Brainstorming State

Superpowers `brainstorming` skill'i aktifti. Sokratik akış:

| Soru | Durum | Cevap |
|------|-------|-------|
| **1** — Proje nedir? | ✅ | Oto yıkama değil. Armut tarzı siteler için user'ın geliştirdiği teknoloji kataloğu. |
| **2** — Birincil amaç? | ✅ | AI-consumable karar motoru. Claude feature'ları okur → katalogdan otomatik tech/animation/transition seçer → user'a sunar → onayla implement. |
| **3** — Asıl kullanıcı? | ✅ | Varyant D — Primary Claude, Secondary user (approval), discovery UI opsiyonel Faz 2. |
| **4** — Item tipolojisi? | ⏳ **BEKLİYOR** | Atom vs Preset vs İki katmanlı vs Başka. Cevap verilmeden data şeması yazılamaz. |

### Soru 4'ün Seçenekleri (kaldığımız yer)
**A) Atom seviyesi** — her item tek bir şey: `tech` (Next.js, R3F), `animation`
(staggered reveal), `transition` (page-peel), `3d-scene` (hero sahnesi),
`component` (pricing card). Claude kombinasyon seçer.

**B) Preset seviyesi** — her item komple paket: "Cinematic SaaS" = Next.js +
Motion + R3F hero + glass cards + staggered reveal. Claude tek paket seçer.

**C) İki katmanlı** — hem atomlar hem preset'ler. Preset'ler atom
kombinasyonu olarak tanımlı. Claude önce preset seçer, gerekirse atom swap eder.

**D) Başka** — user açıklayacak.

### Önceki Sorularda Çıkan Ek Netler
- User kataloga girip gezmeyecek ama "ne işe yarıyor bilsem seçmek isteyebilirim"
  dedi → discovery UI ikincil öncelik, terk edilmedi.
- 3D/animasyon katalog da aynı mantıkla — user girip bakmıyor, Claude
  implement öncesi seçimini sunuyor.

---

## 3. Mimari Kararlar (Locked)

### Stack (ARASTIRMA.md §10'da gerekçeler)
| Katman | Seçim | Neden |
|--------|-------|-------|
| Framework | **Next.js 16 + React 19** | RSC, React Compiler, ISR 800 item için |
| Styling | **Tailwind CSS v4 (Oxide)** | `@theme` direktifi Claude Design bundle ile birebir uyumlu |
| UI Library | **shadcn/ui** | Component ownership + AI-friendly generation |
| CMS / Data | **Payload CMS 3.0 (Postgres)** | Next-native, RSC Local API, 3D asset custom field |
| 3D interaktif | **React Three Fiber + drei** | Kontrol ve ekosistem |
| 3D hero hızlı | **Spline** (@splinetool/react-spline) | No-code, 30dk |
| Animation | **Motion** (eski Framer Motion) | MIT, native API, React-first |
| Virtualization | **TanStack Virtual** | 800 item 60fps, grid mode |
| Asset pipeline | **glTF + Draco + KTX2 + WebP poster** | <500KB/model |
| Deploy | **Vercel** (ya da self-host Payload ile aynı container) | — |

### Kural
**Liste'de ASLA 800 canlı Canvas.** Poster PNG, detay'da canlı `<Canvas>`.
Discovery UI yapılırsa bile bu kural geçerli.

### Skills Stack (install etmen gerekenler)
```bash
/plugin marketplace add anthropics/skills
/plugin install superpowers@claude-plugins-official
/plugin install frontend-design@anthropic-agent-skills
```

Aktif kullanılacak skill'ler:
- `brainstorming` — spec yazımı (şu an bu fazdayız)
- `writing-plans` — görev ayrıştırma
- `dispatching-parallel-agents` — komponent üretim paralelliği
- `test-driven-development` — RED-GREEN-REFACTOR
- `subagent-driven-development` — her görev taze agent
- `frontend-design` — jenerik görünümden kaçınma
- `verification-before-completion` — Lighthouse/a11y
- `systematic-debugging` — bug → paralel multi-angle

---

## 4. Claude Design Entegrasyonu

17 Nisan 2026 çıktı. Opus 4.7 powered. Akış:

```
brainstorming spec  →  Claude Design'a prompt  →  3-5 visual varyant  →
bir varyant seç  →  handoff bundle (tokens.css + components/ + design-spec.md)
→  Claude Code'a handoff/ dizinini ver  →  Next.js + Tailwind v4 + shadcn
iskelet üretimi  →  Payload + 3D katmanı
```

**Rate limit uyarısı:** Claude Design kotası Pro/Max planına sayılıyor;
"yarım saat kullandım bir hafta kilitlendim" raporları var. Spec hazır olmadan
prompt atmak yasak.

---

## 5. Mevcut Repo Durumu

```
design-claude/   (önceden carwashapp)
├── ARASTIRMA.md  — Tam araştırma raporu (577 satır, 13 bölüm)
└── CLAUDE.md     — Bu dosya (session hafızası)
```

**Branch:** `claude/research-skills-optimization-r8dhm`
**Commits:**
- `bcbd2ed` — wipe repo, add detailed Turkish research
- `d5d1a06` — expand research with Claude Design, Opus 4.7, 2026 stack

**ARASTIRMA.md içeriği:**
1. Skill kavramı
2. obra/superpowers metodolojisi
3. Dispatching parallel agents
4. Multi-angle investigation
5. anthropics/frontend-design
6. 5 skill kombosu
7. Pratik sonuç
8. Claude Design deep dive
9. Opus 4.7
10. 2026 stack karar matrisi
11. 800 item mimarisi
12. 6 fazlı iş akışı
13. Tablo halinde tavsiyeler

---

## 6. Senin İlk Aksiyonun (Yeni Session)

1. Bu dosyayı (`CLAUDE.md`) baştan sona oku. ✅
2. `ARASTIRMA.md`'yi baştan sona oku.
3. User'a **Soru 4'ü tekrar sor** (atom / preset / iki katmanlı / başka).
4. Cevabı al → spec yazmaya geç:
   `docs/superpowers/specs/2026-04-18-design-claude-catalog-design.md`
5. Spec onaylandıktan SONRA implementasyon skill'lerine geç.

### Yasak Davranışlar
- Soru 4 cevaplanmadan data şeması yazma.
- Spec olmadan kod üretme (`brainstorming` skill'i sert kapı).
- 800 item'ı canlı render eden herhangi bir şey önerme.
- "Basit, hemen yapalım" deme — kaçınma red flag.

### Kayıp Olursa
User'a şu soruyu sor: *"Soru 4 — Katalog'daki bir item nedir? Atom seviyesi (A),
preset seviyesi (B), iki katmanlı (C), başka (D)?"*

---

## 7. User Tercihleri

- **Dil:** Türkçe. Her zaman Türkçe yaz.
- **Stil:** Kısa, doğrudan. Gereksiz nezaket yok.
- **Karar modu:** User mantıklı yolu ben seçmemi bekler — alternatif sunmak
  yerine net tavsiye ver, gerekçeyle.
- **Push/commit:** User istemeden push etme. Commit için de onay al.

---

## 8. Bilinen Teknik Kısıt

Her session bir GitHub repo path'ine scope'lanır (proxy-level). Başka repo'ya
erişim 502 "repository not authorized" verir. Bu session `design-claude` için.
Eğer user "şu repoya bak" derse — bu scope dışıysa sistem engelini açıkla,
alternatif öner (rename, yeni session).
