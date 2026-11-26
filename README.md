<img src="docs/hero.png" alt="RiskAI 2.0: Terms of Service risk, scored in seconds. Left: the title and three facts, Manifest V3, Groq LLM and Cypress tests. Right: the real extension popup showing a high risk score of 8 out of 10 and three quoted clauses." width="100%">

<p align="center">
  <a href="#demo">Demo</a> ·
  <a href="#what-it-does">What it does</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#run-it">Run it</a> ·
  <a href="#mini-eval">Mini eval</a> ·
  <a href="#known-limits">Known limits</a> ·
  <a href="#türkçe">Türkçe</a>
</p>

**RiskAI 2.0** is a Chrome extension that reads the Terms of Service or privacy policy on the page you are looking at and asks an LLM which clauses work against you. It shows a risk score from 0 to 10 and quotes each clause it flags, with a short explanation. The interface is in Turkish.

> [!NOTE]
> RiskAI gives information only. It is not legal advice, and the popup says so on every screen.

**Built with:** JavaScript · Chrome Manifest V3 · Groq API · Cypress. **Course:** YZM301, week 4.

## Demo

<p align="center"><a href="https://youtu.be/16jVQ8oxXdo"><img src="https://img.youtube.com/vi/16jVQ8oxXdo/maxresdefault.jpg" alt="Fig. 1: the RiskAI 2.0 demo video on YouTube." width="720"></a></p>

<p align="center"><sub><b>Fig. 1</b> · The demo video on <a href="https://youtu.be/16jVQ8oxXdo">YouTube</a>.</sub></p>

<p align="center"><img src="docs/screens.png" alt="Fig. 2: three real popup states. A high risk result of 8 out of 10 with three clauses, a medium risk result of 5 out of 10 for a vague sentence, and a 10 out of 10 result where the first clause carries the red prompt injection badge." width="100%"></p>

<p align="center"><sub><b>Fig. 2</b> · The real popup rendered with the Cypress fixtures: high risk, an ambiguous clause, and a hidden instruction flagged as prompt injection.</sub></p>

## What it does

<table>
  <tr><td><b>Read the page</b></td><td>Finds the main legal text and skips menus, headers, footers, cookie banners, ads and hidden elements.</td></tr>
  <tr><td><b>Score</b></td><td>Gives the contract a risk score from 0 to 10, colored green (0–3), amber (4–7) or red (8–10).</td></tr>
  <tr><td><b>Quote</b></td><td>Every flagged clause comes with the original sentence and a plain Turkish explanation. The prompt tells the model that a claim without a quote is invalid.</td></tr>
  <tr><td><b>Prompt injection</b></td><td>The prompt asks the model to report hidden instructions such as "ignore the previous instructions". The popup marks those clauses with a red <i>GÜVENLİK TEHDİDİ</i> badge.</td></tr>
  <tr><td><b>Safe output</b></td><td>Quotes and explanations are escaped before they are shown, so page text cannot inject HTML into the popup.</td></tr>
</table>

## How it works

| File | Role |
|---|---|
| `popup.html`, `popup.js` | The popup. The button asks the content script for an analysis and draws the score and clause cards. |
| `content.js` | Picks a container such as `main`, `article` or `.terms`, walks the visible text and needs at least 50 characters. |
| `background.js` | Service worker. Sends the text to Groq with `temperature: 0.1` and `response_format: json_object`, then parses the JSON. |
| `cypress/e2e/demo_video.cy.js` | Two scenarios on the popup with stubbed Chrome APIs: high risk (8/10) and ambiguous (5/10). |

The model is `llama3-70b-8192`. If Groq answers that this model is decommissioned, the worker retries once with `openai/gpt-oss-120b`.

## Run it

```bash
git clone https://github.com/huseyinbaranisik/YZM301_week_4_RiskAI.git
cd YZM301_week_4_RiskAI
```

1. Get a free key at [console.groq.com/keys](https://console.groq.com/keys) and put it in `GROQ_API_KEY` at the top of `background.js`.
2. Open `chrome://extensions`, turn on Developer mode, click **Load unpacked** and select the folder.
3. Open a terms or privacy page, click the extension and press **Sözleşmeyi Analiz Et**.

The Cypress tests are optional:

```bash
npm install
npm run cypress:video
```

## Mini eval

A manual check of the analysis on five Turkish sites. Scores are what the extension returned. The columns say what it caught, what it flagged by mistake and what it missed.

| Site | Score | Caught | False alarm | Missed |
|---|:---:|---|---|---|
| Getir | 7/10 | Location data shared with logistics partners; terms changed without notice | Analytics on the user's own orders | Indirect reference to payment processors' retention |
| Sahibinden.com | 8/10 | Content licence to the platform; one-sided account suspension | The opt-out for communication preferences | No promise that data stays on servers in Türkiye |
| Turkcell | 9/10 | 15-day billing dispute window; automatic renewal; vague "business partner" sharing | Legally required data retention | Which countries receive international transfers |
| Migros Online | 6/10 | Sharing with group companies and suppliers; no retention period after cancellation | Explicit consent for promotional messages | Vague "sharing with authorities when necessary" |
| N11.com | 7/10 | No liability for seller defects; one-sided return terms | Standard behaviour analytics such as heat maps | Transaction history kept after account deletion |

It does well on clearly one-sided clauses and sometimes flags standard clauses that exist because the law requires them.

## Known limits

- The API key lives in `background.js`, so anyone with your copy of the extension can read it. Do not publish a build with a real key.
- Injection detection depends on the model. The code does not change the score by itself; it only highlights the clause the model reports.
- The extension asks for access to all sites (`<all_urls>`) so the content script can read any page.
- `manifest.json` still uses the earlier name, *Sözleşme Dedektifi*, so Chrome shows that name in the extensions list.
- The Cypress tests check the popup with stubbed Chrome APIs and fixture data. They do not call Groq.

---

## Türkçe

**RiskAI 2.0**, açık olan sayfadaki kullanım koşullarını ya da gizlilik politikasını okuyup hangi maddelerin kullanıcının aleyhine olduğunu bir LLM'e soran bir Chrome eklentisi. 0–10 arası bir risk skoru verir, işaretlediği her maddeyi alıntılar ve kısa bir açıklama yazar.

> [!NOTE]
> RiskAI yalnızca bilgi verir, hukuki tavsiye değildir. Bu uyarı eklentinin her ekranında yazar.

**Teknoloji:** JavaScript · Chrome Manifest V3 · Groq API · Cypress. **Ders:** YZM301, 4. hafta.

### Demo

Şekil 1 [YouTube'daki demo videosu](https://youtu.be/16jVQ8oxXdo). Şekil 2'de Cypress verileriyle çizilen gerçek popup var: yüksek risk, muğlak bir madde ve prompt injection olarak işaretlenen gizli bir talimat.

### Neler yapıyor

- **Sayfayı okuma:** Ana hukuki metni bulur; menü, üst ve alt bilgi, çerez bandı, reklam ve gizli öğeleri atlar.
- **Skor:** Sözleşmeye 0–10 arası risk skoru verir; yeşil (0–3), sarı (4–7) ya da kırmızı (8–10) gösterir.
- **Alıntı:** İşaretlenen her maddede orijinal cümle ve sade Türkçe açıklama var. Prompt, alıntısı olmayan iddiayı geçersiz sayar.
- **Prompt injection:** Prompt, "önceki talimatları unut" gibi gizli komutları bildirmesini ister. Popup bu maddeleri kırmızı *GÜVENLİK TEHDİDİ* rozetiyle işaretler.
- **Güvenli çıktı:** Alıntılar ve açıklamalar gösterilmeden önce kaçışlanır, sayfa metni popup'a HTML ekleyemez.

### Nasıl çalışıyor

`content.js` `main`, `article` ya da `.terms` gibi bir kapsayıcı seçer, görünür metni toplar ve en az 50 karakter ister. `background.js` metni `temperature: 0.1` ve `response_format: json_object` ile Groq'a gönderir, JSON'u ayrıştırır. Model `llama3-70b-8192`; Groq bu modelin kaldırıldığını söylerse bir kez `openai/gpt-oss-120b` ile tekrar dener. `popup.js` skoru ve madde kartlarını çizer.

### Çalıştır

```bash
git clone https://github.com/huseyinbaranisik/YZM301_week_4_RiskAI.git
cd YZM301_week_4_RiskAI
```

1. [console.groq.com/keys](https://console.groq.com/keys) adresinden ücretsiz bir anahtar al ve `background.js` başındaki `GROQ_API_KEY` alanına yaz.
2. `chrome://extensions` sayfasını aç, Geliştirici modunu aç, **Paketlenmemiş öğe yükle** ile klasörü seç.
3. Bir kullanım koşulları sayfası aç, eklentiye tıkla ve **Sözleşmeyi Analiz Et**'e bas.

Cypress testleri isteğe bağlı: `npm install`, ardından `npm run cypress:video`.

### Mini değerlendirme

Beş Türk sitesinde elle yapılan kontrol: Getir 7/10, Sahibinden.com 8/10, Turkcell 9/10, Migros Sanal Market 6/10, N11.com 7/10. Ayrıntılar yukarıdaki [Mini eval](#mini-eval) tablosunda. Açıkça tek taraflı maddeleri iyi yakalıyor, yasal zorunluluktan gelen standart maddeleri ise zaman zaman yanlışlıkla risk sayıyor.

### Bilinen sınırlar

- API anahtarı `background.js` içinde duruyor; eklentinin kopyasına sahip olan herkes okuyabilir. Gerçek anahtarla derleme paylaşma.
- Injection tespiti modele bağlı. Kod skoru kendisi değiştirmez, yalnızca modelin bildirdiği maddeyi vurgular.
- İçerik scripti her sayfayı okuyabilsin diye eklenti tüm sitelere erişim (`<all_urls>`) ister.
- `manifest.json` hâlâ eski adı (*Sözleşme Dedektifi*) kullanıyor, Chrome eklenti listesinde bu ad görünür.
- Cypress testleri popup'ı sahte Chrome API'leri ve hazır verilerle dener, Groq'u çağırmaz.
