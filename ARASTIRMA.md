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
