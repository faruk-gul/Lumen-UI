# Lumen UI — Storybook Design System

> Modern, erişilebilir ve tema destekli bir UI component kütüphanesi showcase'i.
> Tek bir HTML dosyasında, 24 component, 9 interaktif özellik.

**Öğrenci:** Faruk Gül &nbsp;·&nbsp; **No:** 24080410022 &nbsp;·&nbsp; **Ders:** Web Programlama / Hafta 1

---

## Canlı Demo

İki yol var:

1. **GitHub Pages üzerinden (önerilen):** [faruk-gul.github.io/Lumen-UI](https://faruk-gul.github.io/Lumen-UI)
2. **Lokalde:** `index.html` dosyasını tarayıcıda aç — kurulum gerekmez.

---

## Özellikler

- **24 component**, 5 kategoride: Form, Feedback, Display, Layout, Navigation
- **Dark + Light mode**, 10 renk paletiyle runtime Theme Customizer
- **Command Palette** (`Cmd/Ctrl + K`) — section/action/component arama
- **Interactive Playground** — her componentin canlı preview + kaynak kodu + props paneli
- **Multi-framework** source switcher — React / HTML / Vue
- **Klavye kısayolları**: `?`, `/`, `T`, `C`, `Esc`, `Enter`, `↑` `↓`
- **Scroll progress bar**, **back-to-top button**
- **Changelog & Roadmap timeline** (v0.1 → v2.0)
- **FAQ + karşılaştırma tablosu** (shadcn · MUI · Chakra vs Lumen)
- **Single-file**: hiçbir build adımı gerekmez, tarayıcıda direkt çalışır

---

## Ekran Görüntüleri

| Başlık / Hero | Component Kataloğu |
|---|---|
| ![](screenshots/01-title.jpg) | ![](screenshots/02-catalog.jpg) |

| Theming & Dark Mode | Ekstra Özellikler |
|---|---|
| ![](screenshots/03-theming.jpg) | ![](screenshots/04-features.jpg) |

| Command Palette | Klavye Kısayolları |
|---|---|
| ![](screenshots/05-command-palette.jpg) | ![](screenshots/06-shortcuts.jpg) |

---

## Klasör Yapısı

```
Lumen-UI/
├── index.html                          # Ana dosya (4.746 satır · 187 KB)
├── README.md                           # Bu dosya
├── LICENSE                             # MIT
├── .gitignore
├── presentation/
│   └── Storybook-Design-System-Sunum.pptx   # 14 slaytlık proje sunumu
├── screenshots/                        # README için görüntüler (6 adet .jpg)
└── legacy/
    ├── lumen-playground.html
    └── storybook-design-system-v1.html
```

---

## Teknoloji Yığını

| Katman | Kullanılan |
|---|---|
| Markup | HTML5 (semantik) |
| Styling | CSS3 (Variables, Grid, Flexbox, `color-mix()`) |
| Interactivity | Vanilla JS — framework yok |
| Örnek kodlar | TypeScript + React |

**Build adımı yok.** Dosyayı tarayıcıda açarsan çalışır.

---

## GitHub Pages Kurulumu

Canlı demo için Pages'i aktif etmen yeterli:

1. Repo'nun `Settings` sekmesine git
2. Sol menüden **Pages**'a tıkla
3. **Build and deployment** altında:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` — klasör: `/ (root)`
4. **Save** de
5. 1-2 dakika sonra `https://faruk-gul.github.io/Lumen-UI` aktif olur

---

## Klavye Kısayolları

| Kısayol | İşlev |
|---|---|
| `Cmd` / `Ctrl` + `K` | Command Palette aç |
| `?` | Klavye kısayolları paneli |
| `/` | Arama çubuğuna odaklan |
| `T` | Tema değiştir (dark ↔ light) |
| `C` | Theme Customizer panelini aç |
| `↑` `↓` | Palette içinde navigasyon |
| `Enter` | Seçimi uygula |
| `Esc` | Açık olan modal'ı kapat |

---

## Componentler

**Form:** Button · Input · Textarea · Checkbox · Switch · Radio · Select · Slider
**Feedback:** Alert · Toast · Tooltip · Progress · Spinner
**Display:** Card · Badge · Avatar · Chip · Rating · Skeleton · Divider
**Layout:** Accordion · Modal
**Navigation:** Tabs · Breadcrumb · Pagination

---

## Lisans

MIT — ayrıntılar için [LICENSE](LICENSE) dosyasına bak.

---

*Bu proje, Web Programlama dersi Hafta 1 ödevi (40 puan) kapsamında hazırlanmıştır.*
