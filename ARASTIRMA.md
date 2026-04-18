# Claude Skills Araştırma Raporu

Fotoğraflardaki skill'lerin ne olduğu, nerelerde işe yaradığı ve hangi
yöntemlerin üst üste bindirildiğinde daha iyi çıktı ürettiğinin detaylı analizi.

---

## 1. Genel Kavram: "Skill" Nedir?

Skill'ler; Claude'un belirli görevleri **tekrar tekrar, tutarlı biçimde**
yapabilmesi için dinamik olarak yüklenen bilgi + talimat + script paketleridir.
Bir skill asgari şu yapıdadır:

```
skills/<skill-adi>/
  SKILL.md         # YAML frontmatter (name, description) + talimatlar
  references/...   # Ek kaynaklar, örnekler
  scripts/...      # (opsiyonel) çalıştırılabilir yardımcılar
```

Claude, kullanıcının isteğiyle eşleşen bir skill gördüğünde onu **yanıt
vermeden önce** çağırır. Skill'ler "sadece belge" değil, **zorunlu takip
edilecek talimatlardır**. Bu, modelin disipline edilmesini ve her seferinde
aynı kalitede çıktı üretmesini sağlar.

Kurulum:
- Claude Code: `/plugin marketplace add anthropics/skills` ardından
  `/plugin install <skill>@<marketplace>`
- Kısa yol olarak: `claude /install anthropics/frontend-design` gibi tek
  satırlık komutlar (3. fotoğraftaki yöntem).

---

## 2. obra/superpowers — Agentic Skill Framework (1. Fotoğraf)

**Depo:** <https://github.com/obra/superpowers> · 30k yıldız, MIT, Jesse Vincent
(Prime Radiant). Anthropic'in resmi plugin marketplace'inde de yer alıyor.

Superpowers bir tek skill değil, **komple bir yazılım geliştirme metodolojisidir**.
Altı fazlı kapalı bir döngüye sahiptir:

| Faz | Skill | Ne yapar |
|-----|-------|----------|
| 1 | **brainstorming** | Kod yazmadan önce Sokratik sorularla tasarımı netleştirir. Her mesajda **tek soru** sorar, 2–3 alternatif sunar, `docs/superpowers/specs/YYYY-MM-DD-<konu>-design.md` dosyasına spec yazar. Kullanıcı onayı vermeden **hiçbir implementasyon skill'i çalışmaz** — sert kapı. |
| 2 | **git-worktree-management** | Tasarım onaylanınca izole bir worktree + branch oluşturur; testlerin temiz baseline'ı doğrulanır. |
| 3 | **writing-plans** | İşi 2–5 dakikalık görevlere böler. Her görevde **tam dosya yolu, tam kod, doğrulama adımı** zorunludur. |
| 4 | **subagent-driven-development** | Her görev için **taze bir subagent** dispatch edilir. İki aşamalı review: (a) spec uyumluluğu, (b) kod kalitesi. Claude 2 saat boyunca otonom çalışabilir. |
| 5 | **test-driven-development** | RED-GREEN-REFACTOR zorunlu. Anti-pattern referansı skill içinde. |
| 6 | **requesting-code-review** | Plan + kodu karşılaştırır; kritik sorunlar ilerlemeyi bloklar. |

**Ek skill'ler:**
- `verification-before-completion` — "bitti" demeden önce kanıt toplar
- `systematic-debugging` — 4 fazlı kök-neden analizi
- `dispatching-parallel-agents` — aşağıda ayrı bölüm
- `writing-skills` — yeni skill yazmak için meta-skill
- `using-superpowers` — giriş/omurga skill'i; kuralları dayatır

### 2.1 `using-superpowers` Omurga Kuralı

Skill kitabının ilk cümlesi nettir: *"Invoke relevant or requested skills BEFORE
any response or action."* **%1 olasılıkla bile** uyan bir skill varsa çağrılır.
Tipik kaçınma bahaneleri ("bu çok basit", "önce bakayım", "hızlıca yaparım")
kırmızı bayrak olarak işaretlenir. Talimat hiyerarşisi:

1. Kullanıcı talimatları (CLAUDE.md, doğrudan istek)
2. Superpowers skill'leri (varsayılanları geçersiz kılar)
3. Sistem promptu

### 2.2 Kullanışlı Olduğu Yerler
- Üretim kodu yazdığın, 2+ saatlik otonom akış isteyen projeler.
- Test kültürü olan ya da kurulması gereken repo'lar.
- "AI çıktısını tekrar düzelt" döngüsünden kurtulmak istediğin işler — **spec
  gate + TDD** yanlış yolun erken tespitini sağlar.

---

## 3. Dispatching Parallel Agents (2. Fotoğraf — "in parallel")

**Prensip:** Birbirinden bağımsız N tane problemi **N taze subagent**'e aynı anda
dağıt. Her birinin kendi izole context'i olur; senin session context'in korunur.

### 3.1 Ne Zaman Kullanılır
- 3+ **bağımsız** hata (farklı test dosyaları, farklı alt sistemler).
- Her problem diğerinden habersiz çözülebiliyorsa.
- Paylaşılan state yoksa.

**Kullanma:** Hatalar birbirine bağlıysa, tam sistem context'i gerekiyorsa ya da
agent'lar aynı dosyalara yazacaksa — çakışır.

### 3.2 Dispatch Şablonu
Her agent'a verilen prompt şu kalıpta olmalı:

> "Fix the 3 failing tests in `[dosya]`. These tests verify `[ne]`. Root cause
> appears to be `[timing/logic issue]`. Your task: identify root cause, fix by
> `[yaklaşım]`, return summary of findings. Do NOT `[kısıt]`."

Kötü: *"Tüm testleri düzelt"* → agent kaybolur.
İyi: *"`agent-tool-abort.test.ts` içindeki 3 testi düzelt, hatalar şu, kök-neden
muhtemelen şu"* → odaklı.

### 3.3 Gerçek Örnek (obra'nın verdiği)
6 hatalı test, 3 dosya:

- **Agent 1:** `agent-tool-abort.test.ts` → timing → event-based wait'e geçti
- **Agent 2:** `batch-completion-behavior.test.ts` → event struct bug fix
- **Agent 3:** `tool-approval-race-conditions.test.ts` → async execute bekleme eklendi

Üçü paralel; sıfır çakışma; seri çözümünün 1/3 süresinde biter.

---

## 4. Multi-Angle Investigation (3. ve 5. Fotoğraflar — "different angle", "rules")

Bu, parallel-agents'ın bir **özel türevidir**: tek bir dosya/bug için **farklı
bakış açılarından** aynı anda araştırma yapan agent'lar dispatch etmek.

Fotoğraftaki akışa bak:

```
Focusing on src/lib/auth.ts
├── git log --follow --all -- src/lib/auth.ts     (tarihsel evrim)
├── git blame -L 38,50 src/lib/auth.ts            (her satırın sorumlusu)
├── git show e91b4fa --stat                       (kritik commit'in etkisi)
└── git diff 7d02e1c..e91b4fa -- auth.ts          (regresyon noktası)
```

Ardından **Agent 4 bir FINDING raporluyor:** "The null guard `if (!user)` existed
in…" — yani bir agent tarihsel diff'i incelemiş, eksik null-guard'ın `e91b4fa`
commit'inde silindiğini bulmuş.

### 4.1 Farklı Açılar Kalıbı

Tek hataya 3–5 bağımsız hipotez üreten subagent dispatch edilir:

| Agent | Açı | Komutları |
|-------|-----|-----------|
| 1 | **Tarihsel** | `git log --follow`, `git blame`, `git show`, `git bisect` |
| 2 | **Statik** | Çağrı grafiği, tip hatası, lint kuralı |
| 3 | **Runtime** | Log, repro test, stack trace |
| 4 | **Spec/Belge** | README, PR açıklamaları, issue'lar |
| 5 | **Bağımlılık** | `package.json` diff, lockfile değişimleri |

Her agent **kendi FINDING raporunu** döner. Koordinator (sen / ana Claude)
raporları birleştirip **en çok kanıtlanan hipotezi** seçer. Üç agent bağımsız
olarak aynı cevaba yakınsadıysa güven yüksektir.

### 4.2 Kullanışlı Olduğu Yerler
- "Üretim bug'ı + kök-neden belirsiz" durumlar.
- Legacy kod arkeolojisi (`auth.ts`, `payments.ts` gibi kritik modüller).
- Regresyon avı: "dün çalışıyordu, bugün çalışmıyor".
- Security review: aynı dosyaya 3 farklı tehdit modeli uygulatmak.

---

## 5. anthropics/frontend-design (4. Fotoğraf — "installs")

**Kurulum:** `claude /install anthropics/frontend-design`

Amaç: "Generic AI slop" görünümünden kaçınarak **production-grade, ayırt edici**
frontend üretmek. Skill, kodlamadan önce şu boyutlarda **cesur bir estetik yön**
belirlemeni dayatır:

### 5.1 Design Thinking Framework
- **Purpose & Audience** — problem ve kullanıcı
- **Tone** — minimalist / maximalist / retro-futuristic / brutalist / art deco…
  birine **tamamen** commit et.
- **Technical Constraints** — framework, performans, a11y
- **Differentiation** — bir tane unutulmayacak element

> "Bold maximalism and refined minimalism both work — the key is intentionality,
> not intensity."

### 5.2 Boyutlar
| Alan | Kural |
|------|-------|
| **Typography** | Arial/Inter/Roboto **yasak**. Karakterli display font + rafine body font eşleştir. |
| **Color** | Dominant renk + keskin vurgular. Eşit dağıtılmış "timid" paletler batar. Mor gradient + beyaz gibi klişeden kaç. |
| **Motion** | Sayfa yüklemesinde staggered reveal (animation-delay). HTML'de CSS-only, React'te Motion kütüphanesi. |
| **Spatial** | Asymmetry, overlap, diagonal flow. Grid'i **bilerek** kır. |
| **Backgrounds** | Gradient mesh, noise, geometric pattern, layered transparency, drama gölgeler, grain overlay. |

### 5.3 Kullanışlı Olduğu Yerler
- Landing page, marketing sitesi, portföy.
- Artifact üretimi (poster, infografik).
- "Cursor/Copilot tasarımı ucuz duruyor" şikayetinin panzehiri.
- Dashboard'un rakiplerinden ayrışması gerektiğinde.

---

## 6. Üst Üste Bindiği Zaman Daha İyi Çıktı Veren Kombinasyonlar

Asıl güç tek skill'de değil; **doğru sıralamada zincirlemede**.

### Kombo A — "Yeni Feature'ı Sıfırdan Ship Et"
```
brainstorming  →  writing-plans  →  git-worktree
     ↓
subagent-driven-development  (her görev için taze agent)
     ↓
test-driven-development  (her agent RED-GREEN-REFACTOR)
     ↓
requesting-code-review  →  verification-before-completion
```
**Neden iyi:** Spec gate yanlış yönü erken yakalar; TDD regresyon güvencesi;
subagent izolasyonu ana context'i temiz tutar; review kritik bug'ı merge öncesi
bloklar. Saatlerce otonom akış.

### Kombo B — "Üretim Bug'ı, Kök-Neden Bilinmiyor"
```
systematic-debugging  (4 fazlı çerçeve)
     ↓
dispatching-parallel-agents  +  multi-angle investigation
  ├─ Agent: git archaeology (log/blame/show)
  ├─ Agent: runtime repro + log
  └─ Agent: dependency diff
     ↓
findings birleştir  →  TDD ile failing test yaz  →  fix  →  verify
```
**Neden iyi:** 3 bağımsız hipotez paralel ilerler; yakınsayan bulgu yüksek
güven verir; fix TDD döngüsüne girince regresyon geri dönmez.

### Kombo C — "Landing Page / Marketing Sayfası"
```
brainstorming  (tone + audience netleşsin)
     ↓
frontend-design  (estetik yön: ör. brutalist + neon accent)
     ↓
writing-plans  (komponent komponent görev)
     ↓
subagent-driven-development  (her komponenti ayrı agent render eder)
     ↓
verification-before-completion  (görsel + a11y + Lighthouse)
```
**Neden iyi:** Brainstorming kapsam hatasını önler; frontend-design jenerik
görünümü engeller; paralel komponent üretimi hızlandırır; verification "bitti"
yalanını keser.

### Kombo D — "Legacy Dosya Refactor"
```
multi-angle investigation  (dosyanın evrimini anla)
     ↓
brainstorming  (refactor stratejisini müzakere et)
     ↓
writing-plans  +  git-worktree  (geri dönülebilir branch)
     ↓
TDD characterization tests  (mevcut davranışı kilitle)
     ↓
subagent-driven refactor  +  code review
```
**Neden iyi:** Niyeti anlamadan değiştirmezsin; characterization testler
davranışı dondurur; worktree risk sınırlar.

### Kombo E — "Monorepo Paralel Test Fix"
```
dispatching-parallel-agents
  ├─ Agent: packages/auth testleri
  ├─ Agent: packages/billing testleri
  └─ Agent: packages/web testleri
     ↓
her agent kendi worktree'sinde, kendi TDD döngüsünde
     ↓
merge edip full-suite run  →  verification
```
**Neden iyi:** Worktree izolasyonu çakışmayı keser; paralellik toplam süreyi
bölür; tek tek hiçbir agent ana context'i kirletmez.

---

## 7. Bu Depo İçin Pratik Sonuç

Bu proje (`carwashapp`) için önerilen minimum kurulum:

1. `claude plugin install superpowers@claude-plugins-official`
2. `claude /install anthropics/frontend-design`
3. İlk görevde: **brainstorming**'i zorla (spec yaz).
4. UI çalışmasında: **frontend-design**'ı aktif tut.
5. Bug çıkarsa: **dispatching-parallel-agents** + multi-angle kombo.
6. Her feature: **TDD + subagent-driven + verification** zinciri.

Böylece: jenerik AI görünümü yok, kök-neden bilinmeden fix yok, test'siz merge
yok, context patlaması yok.

---

---

## 8. Claude Design (17 Nisan 2026 — Yeni)

**Ne:** Anthropic Labs'in Figma + Canva + v0 karışımı. Opus 4.7 powered.
Prompt'tan polished prototype, slide, one-pager, website üretir. Rakip
değil **tamamlayıcı** olarak konumlanıyor.

### 8.1 Özellikler
- **Design System Onboarding:** Onboarding'de kodbase + tasarım dosyaları
  okunur; her sonraki proje senin renk/tipografi/komponentini otomatik kullanır.
- **Refinement:** Konuşma, inline comment, direkt edit, **Claude'un ürettiği
  custom slider'lar** (spesifik elemana bağlı — ör. "gradient yoğunluğu" kaydırağı).
- **Export:** Internal URL, klasör, Canva, PDF, PPTX, standalone HTML.
- **Claude Code Handoff Bundle:** Tek komutla komponentler + design tokens +
  copy + interaction notes içeren yapılandırılmış paket çıkar → Claude Code
  terminalinde implement edilir.

### 8.2 Handoff Bundle İçeriği
Raporlanan yapı:
```
handoff/
  design-spec.md          # Tasarım niyeti, akış
  tokens.css              # CSS variables (renk, spacing, type scale)
  components/             # HTML/JSX iskeletleri + props şeması
  copy.md                 # Tüm metinler
  interaction-notes.md    # Hover, tıklama, animasyon kuralları
```
Bu bundle Tailwind v4 `@theme` direktifine birebir uyumlu çıkıyor — stack
seçimini etkiliyor (§10).

### 8.3 Erişim & Kısıt
- Claude Pro, Max, Team, Enterprise (research preview).
- Mevcut plan kotana sayıyor — **PCWorld muhabiri "yarım saat kullanımla bir
  hafta kilitlendim"** yazdı. Yani: önce spec hazırlanacak, Claude Design'a
  körlemesine prompt atılmayacak.
- GitHub repo linki verebilirsin; mevcut stack'i okuyarak brand-aware üretir.

### 8.4 Ne İçin İyi / Kötü
| İyi | Kötü |
|-----|------|
| Hero, landing, pricing, one-pager, slide | 800 item'lı canlı WebGL katalog |
| Design system çıkarma | Runtime state / data-fetch |
| 3–5 varyant hızlı keşif | Accessibility audit, performans tuning |
| Non-designer'ın "bir şey göster" anı | Pixel-perfect Figma muadili iteration |

---

## 9. Opus 4.7 — Modelin Kendisi

Claude Design'ı çalıştıran model. Özet:
- Anthropic'in şu anki **en güçlü vision** modeli.
- Claude Code'da da varsayılan (bu session da Opus 4.7 / 1M context).
- 1M context sayesinde **tüm design system + codebase + handoff bundle**
  aynı anda okunabiliyor — skill'ler (superpowers, frontend-design) bu pencere
  sayesinde gerçekten çalışıyor.

---

## 10. 2026 Stack — Teknolojiler Arası Karar Matrisi

Kullanıcının "700–800 kalemlik, 3D'li, en son teknolojili katalog" için.

### 10.1 Base Framework
| Seçenek | Artı | Eksi | Karar |
|---------|------|------|-------|
| **Next.js 16 + React 19** | RSC, Server Actions stable, React Compiler → otomatik memoization, `after()`/`unauthorized()` stable, ISR → 800 item'ı build'de pre-render | Opinionated | ✅ **Default seçim** |
| Astro 5 | İçerik ağırlıklı site'ta minimum JS | 3D + dinamik state karışık | Eğer katalog %90 statik + detayda 3D ise ikinci aday |
| Remix/React Router 7 | Nested routes güzel | RSC ergonomisi Next kadar değil | Hayır |

### 10.2 Styling / Design System
**Tailwind CSS v4 (Oxide engine).**
- Rust ile yeniden yazıldı → full build 3.5–5×, inkremental 8–100× daha hızlı.
- `tailwind.config.js` gitti; **CSS'te `@theme` ile tanımlanıyor** → Claude
  Design bundle'ın `tokens.css`'i birebir kopyala-yapıştır uyumlu.
- Lightning CSS tek bağımlılık, PostCSS yok.
- `var(--tw-color-*)` olarak tüm token'lar runtime'da erişilebilir → 3D sahne
  içinde de aynı palet.

### 10.3 Komponent Library
**shadcn/ui** (üretmediğin kodu barındırma felsefesi).
- React 19 + Next 16 + Tailwind v4 full destekli.
- `npx shadcn add <component>` → kaynak repo'ya kopyalanır, sen sahiplenirsin.
- 1,189 component + 1,429 blok ekosistem.
- Claude Code handoff'ta shadcn component'i referansı vermek üretimi
  dramatik hızlandırıyor.

### 10.4 3D — Karar Ağacı
800 item 3D gerçekten gerekli mi? Sorgula.

```
Tüm 800 item 3D mi?
├── EVET → Tek <Canvas> + InstancedMesh / <Instances> (R3F) + viewport culling
│          + LOD + list'te statik poster, detay'da interaktif 3D
│          Library: react-three-fiber + @react-three/drei + @react-three/rapier
│          Compression: glTF + Draco + KTX2 (texture) + Meshopt
│          Fallback: WebGL (R3F otomatik; WebGPU %95 destek, %5 fallback)
├── HERO'da 3D, liste normal
│   └── Spline embed (@splinetool/react-spline) — no-code, 30 dk'da hazır
└── Karmaşık state + özel shader
    └── R3F (full control) + TSL (shading language)
```

**Rive:** 2D micro-interaction için (state machine'li loading, button). 3D
değil ama 120fps UI animasyonu için yan destek.

### 10.5 Animasyon
- **Motion** (eski Framer Motion) — React için MIT, native browser API'leri
  kullanıyor, ekosistemin en hızlı büyüyen kütüphanesi. frontend-design skill
  de bunu öneriyor.
- **GSAP** — timeline karmaşıklığında kral ama Webflow-owned, lisans kısıtlı
  (Webflow rakibi ürünlerde yasak). Varsayılan değil.
- **Tailwind Motion** (~5KB) — basit hover/tap için yeter.

### 10.6 Liste Sanallaştırma (800 item için zorunlu)
**TanStack Virtual** (`@tanstack/react-virtual`).
- Headless, 10–15KB.
- 1000+ item'ı 60fps'de scroll.
- Grid virtualization var → katalog için uygun.
- `useVirtualizer({ count: 800, estimateSize: 320, overscan: 5 })`.

### 10.7 CMS / Content
**Payload CMS 3.0** (Next.js-native).
- RSC içinde **Local API** (zero-latency) sorgusu.
- Postgres/Mongo/SQLite seçimi serbest.
- Open-source, vendor lock-in yok.
- Custom field'larla 3D model (glTF) asset'i yönetme kolay.
- 800 item için en uygun — marketer-first olan Sanity'ye göre developer/veri
  odaklı. Çok içerik + marketer'la çalışıyorsan Sanity düşün.

### 10.8 3D Asset Pipeline
```
Blender/DCC → glTF-Transform CLI →
  Draco (geometri, -90%) + Meshopt (daha hızlı decode) +
  KTX2 Basis (texture, -70%) + WebP poster
→ /public/models/*.glb  (~200–500KB/item hedef)
→ Build-time'da her item için poster PNG üret (three-stdlib offscreen render)
→ List'te poster, detay'da `<Suspense>` + `useGLTF` lazy load
```

### 10.9 MCP (Model Context Protocol) Entegrasyonları
- **Figma MCP** — Varsa Figma dosyan, design token + komponent metadata'sını
  direkt Claude Code'a verir. Claude Design handoff'una alternatif/tamamlayıcı.
- **GitHub MCP** — Zaten aktif (bu session'da).
- **Payload MCP / Postgres MCP** — Content query'i agent'a açar.

---

## 11. Büyük Katalog Mimarisi (800 Item Spesifik)

### 11.1 Data Modeli
```ts
// Payload collection: Item
{
  slug, title, category, tags[],
  description_mdx,
  model3d: { src: 'glb', draco: true, poster: 'webp' },
  specs: KeyValue[],
  relatedItems: relationship[]
}
```

### 11.2 Sayfa Mimarisi
| Route | Render | 3D |
|-------|--------|-----|
| `/catalog` | ISR (revalidate 1h) + TanStack Virtual | Poster PNG'ler |
| `/catalog/[cat]` | ISR | Poster PNG'ler |
| `/catalog/[cat]/[slug]` | SSG (800 sayfa build time) | Interaktif `<Canvas>` |
| `/` | SSG | Hero 3D (Spline veya R3F) |

### 11.3 Performans Bütçesi (Lighthouse hedefleri)
- LCP < 2.5s (3G)
- CLS < 0.1
- Liste JS < 200KB gzip
- Detay sayfa JS < 400KB gzip (R3F dahil)
- Her 3D model < 500KB

### 11.4 Erişilebilirlik
- `prefers-reduced-motion` → Canvas'ı pause, staggered reveal kapalı.
- 3D sahnede `role="img"` + `aria-label` (model alt metni).
- Keyboard: Tab'la orbit control değil, açıkça kapat; spec kartlarına odak.

---

## 12. Güncellenmiş Tam İş Akışı — Senin Projen İçin

### Faz 0 — Setup (tek seferlik)
```bash
# Superpowers
/plugin marketplace add anthropics/skills
/plugin install superpowers@claude-plugins-official
/plugin install frontend-design@anthropic-agent-skills

# (Opsiyonel) Ek skill'ler — awesome-claude-skills'ten
npx antigravity-awesome-skills --claude  # 1234+ skill bir anda
```

### Faz 1 — Brainstorming (Claude Code, sıfır kod)
- `brainstorming` skill'i devreye girer.
- Spec: `docs/superpowers/specs/2026-04-18-catalog-site-design.md`
- Sorulacaklar: tone, 3D kapsamı (tümü mü / seçili mi / sadece hero mu),
  kategorizasyon, hedef kullanıcı cihaz profili, SEO önceliği.

### Faz 2 — Claude Design (visual exploration)
- Repo linkini ver → "Read my design system"
- 3–5 varyant üret (örn. brutalist / editorial / neo-minimal).
- Bir varyant seç → Design System + Hero + Catalog List + Detail sayfa mockup.
- **3D**: bu fazda sadece statik render/poster. Gerçek 3D Faz 4'te.
- Export: **Claude Code handoff bundle**.

### Faz 3 — Bundle'ı Koda Aktar
- `handoff/` dizinini repo'ya commit.
- Claude Code'da: "Use the handoff bundle at `handoff/` to scaffold the site
  using Next.js 16 + Tailwind v4 + shadcn/ui."
- `writing-plans` skill'i her komponenti 2–5dk görevlere böler.
- `dispatching-parallel-agents` ile 4–5 komponent paralel üretilir (git
  worktree izolasyonu).

### Faz 4 — 3D Katman
- Asset pipeline kur (glTF-Transform script'i).
- Payload'a `Item` collection + model3d field ekle.
- Hero: Spline embed **veya** R3F (karara göre).
- Detail: R3F + drei `<Stage>` + `useGLTF` lazy.
- List: poster PNG only.
- `dispatching-parallel-agents`: her kategori sayfası paralel scaffolded.

### Faz 5 — Performans & Verification
- `verification-before-completion` skill'i: Lighthouse, bundle analyzer,
  3G throttling test.
- `systematic-debugging` bug'larda.
- `multi-angle investigation` regresyon bulunca.

### Faz 6 — İterasyon
- Claude Design'da **sadece değişen section'ı** yeniden üret (rate limit için
  kritik).
- Her değişiklikte yeni handoff bundle → Claude Code'da targeted merge.

---

## 13. Pragmatik Kararlar (benim tavsiyem)

| Konu | Tavsiye |
|------|---------|
| Framework | Next.js 16 App Router + React 19 + React Compiler açık |
| Styling | Tailwind v4 + CSS variables (Claude Design bundle uyumlu) |
| UI | shadcn/ui (ownership + AI-friendly) |
| 3D hero | Spline (hız) veya R3F (kontrol); **hangisi olacak Faz 1'de karar ver** |
| 3D liste | ASLA 800 canlı Canvas — poster + detay'da canlı |
| Animasyon | Motion (React) + Tailwind Motion (CSS-only mikro) |
| Sanallaştırma | TanStack Virtual grid mode |
| CMS | Payload 3.0 (Postgres) — 800 item + 3D asset'e en uygun |
| Asset | glTF + Draco + KTX2 + WebP poster, <500KB/model |
| Deploy | Vercel (Next 16 native) veya self-host (Payload ile aynı container) |
| Skills kombosu | Kombo A (yeni feature) + Kombo C (landing) + §12 akışı |

---

## Kaynaklar

- [obra/superpowers (GitHub)](https://github.com/obra/superpowers)
- [Jesse Vincent — Superpowers blog](https://blog.fsck.com/2025/10/09/superpowers/)
- [Superpowers — Claude plugin sayfası](https://claude.com/plugins/superpowers)
- [using-superpowers SKILL.md](https://github.com/obra/superpowers/blob/main/skills/using-superpowers/SKILL.md)
- [dispatching-parallel-agents SKILL.md](https://github.com/obra/superpowers/blob/main/skills/dispatching-parallel-agents/SKILL.md)
- [anthropics/skills (GitHub)](https://github.com/anthropics/skills)
- [frontend-design SKILL.md](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)
- [Claude Code subagents docs](https://code.claude.com/docs/en/sub-agents)
- [Parallel subagents — Tim Dietrich](https://timdietrich.me/blog/claude-code-parallel-subagents/)
- [Claude Code git worktree — Morph](https://www.morphllm.com/claude-code-git-worktree)
- [Multi-agent orchestration — Shipyard (2026)](https://shipyard.build/blog/claude-code-multi-agent/)
- [Introducing Claude Design — Anthropic](https://www.anthropic.com/news/claude-design-anthropic-labs)
- [TechCrunch — Claude Design launch (17 Nisan 2026)](https://techcrunch.com/2026/04/17/anthropic-launches-claude-design-a-new-product-for-creating-quick-visuals/)
- [The New Stack — Figma/Canva rival](https://thenewstack.io/anthropic-claude-design-launch/)
- [PCWorld — rate limit deneyimi](https://www.pcworld.com/article/3117811/i-tried-claude-design-for-half-an-hour-im-already-locked-out-for-a-week.html)
- [VentureBeat — Claude Design prompts to prototypes](https://venturebeat.com/technology/anthropic-just-launched-claude-design-an-ai-tool-that-turns-prompts-into-prototypes-and-challenges-figma)
- [Engineer Mejba — Claude Design visual workflow](https://www.mejba.me/blog/claude-design-visual-workflow-claude-code)
- [Vibecoding — Claude Design review](https://vibecoding.app/blog/claude-design-review)
- [Next.js 15 release notes](https://nextjs.org/blog/next-15)
- [Tailwind CSS v4 Oxide deep dive](https://dev.to/dataformathub/tailwind-css-v4-deep-dive-why-the-oxide-engine-changes-everything-in-2026-2595)
- [shadcn/ui — React 19](https://ui.shadcn.com/docs/react-19)
- [React Three Fiber — Scaling performance](https://r3f.docs.pmnd.rs/advanced/scaling-performance)
- [Three.js performance — 100 tips 2026](https://www.utsubo.com/blog/threejs-best-practices-100-tips)
- [WebGPU — All major browsers 2026](https://www.webgpu.com/news/webgpu-hits-critical-mass-all-major-browsers/)
- [TanStack Virtual docs](https://tanstack.com/virtual/latest)
- [Motion vs GSAP 2026](https://satishkumar.xyz/blogs/gsap-vs-motion-guide-2026)
- [Spline.design 2026 guide](https://medium.com/@abhinav.dobhal/spline-design-in-2026-the-complete-guide-to-building-immersive-3d-web-experiences-without-code-097f475b3951)
- [Rive vs Spline vs Figma — motion 2026](https://www.illustration.app/blog/which-tool-wins-for-motion-branding-in-2026-figma-spline-or-rive)
- [Payload vs Sanity vs Strapi 2026](https://dev.to/pooyagolchian/headless-cms-2026-contentful-vs-strapi-vs-sanity-vs-payload-compared-5bi3)
- [glTF-Transform — compression docs](https://gltf-transform.dev/modules/extensions/classes/KHRDracoMeshCompression)
- [Awesome Claude Skills (Composio)](https://github.com/ComposioHQ/awesome-claude-skills)
- [Claude Skills Hub — best 2026](https://claudeskills.info/best/)
- [Figma MCP — Claude plugin](https://claude.com/plugins/figma)
- [Builder.io — Claude Code + Figma MCP](https://www.builder.io/blog/claude-code-figma-mcp-server)
