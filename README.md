# Liora Tools — Free, Ad-Free Client-Side Web Utilities

Open-source reference patterns and lightweight client-side utilities powering [Liora Tools](https://www.lioratools.com) across 7 languages (`en`, `es`, `pt`, `fr`, `de`, `tr`, `ja`).

## Live Localized Implementations
* **German Percentage Calculator:** [Prozentrechner](https://lioratools.com/de/prozentrechner)
* **Turkish Percentage Calculator:** [Yüzde hesaplama](https://lioratools.com/tr/yuzde-hesaplama)
* **Portuguese Percentage Calculator:** [Calculadora de porcentagem](https://lioratools.com/pt/calculadora-de-porcentagem)
* **Spanish Case Converter:** [Cambiar mayúsculas a minúsculas](https://lioratools.com/es/cambiar-mayusculas-a-minusculas)
* **Portuguese Coin Flipper:** [Cara ou coroa](https://lioratools.com/pt/cara-ou-coroa)
* **Japanese Date Calculator:** [nissu keisan](https://www.lioratools.com/ja/nissu-keisan)
* **French Currency Converter (EUR/USD):** [Euro dollar : convertisseur monnaie](https://www.lioratools.com/fr/convertisseur-monnaie) (`/embed/fr/convertisseur-monnaie`)
* **Spanish Christmas Bonus Calculator:** [Calculadora de aguinaldo](https://lioratools.com/es/calculadora-de-aguinaldo) (`/embed/es/calculadora-de-aguinaldo`)
* **Spanish Date Counter:** [Contador de días](https://lioratools.com/es/contador-de-dias) (`/embed/es/contador-de-dias`)
* **Spanish Currency Exchange Rate:** [Tipo de cambio dólar a peso](https://lioratools.com/es/tipo-de-cambio) (`/embed/es/tipo-de-cambio`)
* **Portuguese Currency Converter:** [Conversor de moedas](https://lioratools.com/pt/conversor-de-moedas) (`/embed/pt/conversor-de-moedas`)


---

## 1. Deterministic Comma & Dot Number Parser

Standard `parseFloat()` fails in international applications due to varying decimal and thousands separators (e.g., `1.234,56` vs `1,234.56`). 

### Core Logic & JavaScript Implementation
The parser handles dual-separator prioritization (the last separator acts as the decimal point), single-separator thousands detection (3 trailing digits), and signed percentage delta calculations (`Math.abs(start)`). 

To view or copy the complete `parseLocaleNumber` JavaScript function, refer to the full source implementation.

---

## 2. Safe Auto-Resizing `<iframe>` Embeds

Embedded routes emit `liora-embed-height` postMessages validated against `event.source` to dynamically adjust frame heights safely without layout shifts. For the complete HTML/JS embed snippet, see the full repository documentation.

---

## 3. Cryptographically Fair Randomness

Decision tools like [Cara ou coroa](https://lioratools.com/pt/cara-ou-coroa) utilize `window.crypto.getRandomValues()` to generate unbiased outcomes directly in tab memory. The complete `getFairCoinFlip()` function can be found in the source code.

## Client-Side PDF Utilities (Zero Server Uploads)

All PDF merging, compression, and format conversions run locally in browser memory via `pdf-lib` and `pdf.js`—files never leave the user's device:

### English Utilities Suite (`/en/`)
* **English Tools Hub:** [Liora Tools in English](https://lioratools.com/en)
* **PDF & Image Utilities:** Merge PDF, Compress PDF, JPG to PDF, PDF to Word, Remove Background, Word Counter, and Case Converter.


### Spanish PDF Suite (`/es/`)
* **Merge PDF:** [Unir PDF](https://lioratools.com) (`/embed/es/unir-pdf`)
* **Compress PDF:** [Compresor de PDF](https://lioratools.com) (`/embed/es/compresor-de-pdf`)
* **JPG to PDF:** [JPG a PDF](https://lioratools.com) (`/embed/es/jpg-a-pdf`)
* **PDF to Word:** [PDF a Word](https://lioratools.com) (`/embed/es/pdf-a-word`)

### Portuguese PDF Suite (`/pt/`)
* **Merge PDF:** [Unir PDF](https://lioratools.com) (`/embed/pt/unir-pdf`)
* **Compress PDF:** [Compressor de PDF](https://lioratools.com) (`/embed/pt/compressor-de-pdf`)
* **JPG to PDF:** [JPG para PDF](https://lioratools.com) (`/embed/pt/jpg-para-pdf`)
* **PDF to Word:** [PDF para Word](https://lioratools.com) (`/embed/pt/pdf-para-word`)

## Technical Guides & Articles
* **Spanish Client-Side PDF Guide (Medium):** [Cómo unir, comprimir y convertir archivos PDF en el navegador](https://medium.com/@ryoma19/c%C3%B3mo-unir-comprimir-y-convertir-archivos-pdf-directamente-en-el-navegador-sin-subir-documentos-6bd86fed81ee?sharedUserId=ryoma19)
* **Portuguese Client-Side PDF Guide (TabNews / DEV.to):** [Como unir, comprimir e converter arquivos PDF 100% no navegador](https://www.tabnews.com.br/imfarhan/como-unir-comprimir-e-converter-arquivos-pdf-100-por-cento-no-navegador-sem-enviar-documentos-confidenciais-para-servidores)
* **German Percentage Parser Guide (DEV.to):** [Prozentrechnung direkt im Browser ohne Tracking: Deterministisches Komma- & Punkt-Parsing in JavaScript](https://dev.to/ryoma_c4a504ce1f3301cc1c7/prozentrechnung-direkt-im-browser-ohne-tracking-deterministisches-komma-punkt-parsing-in-chd)
* **Spanish Text Casing Guide (Hashnode):** [Cómo convertir mayúsculas a minúsculas respetando la eñe, las tildes y los apóstrofos directamente en el navegador](https://liora-tools.hashnode.dev/c-mo-convertir-may-sculas-a-min-sculas-respetando-la-e-e-las-tildes-y-los-ap-strofos-directamente-en-el-navegador)
* **French Currency Converter (EUR/USD):** [Euro dollar : convertisseur monnaie](https://dev.to/ryoma_c4a504ce1f3301cc1c7/convertisseur-monnaie-euro-dollar-eurusd-100-cote-client-avec-taux-de-reference-des-banques-58gp)
* **Spanish Aguinaldo Calculator Guide (Medium):** [Cómo calcular tu aguinaldo en segundos desde el navegador (sin subir datos de tu sueldo)](https://medium.com/@ryoma19/c%C3%B3mo-calcular-tu-aguinaldo-en-segundos-desde-el-navegador-sin-subir-datos-de-tu-sueldo-5dd5a78d7dd9)
* **German Browser Utilities Showcase (Feddit):** [Liora Tools – 10 kostenlose Browser-Werkzeuge (Prozentrechner, Passwort-Generator, Arbeitszeitrechner & WLAN-QR) ohne Server-Upload](https://feddit.org/post/38758982)





## License

MIT License — free to use, inspect, and embed.

