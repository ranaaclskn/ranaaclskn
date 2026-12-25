# Merhaba, ben Rana 👋

İstanbul'da yaşayan bir bilgisayar mühendisiyim. **Yapay zekâ destekli uygulamalar**, **Kotlin Multiplatform ile mobil uygulama ve oyun** ve **web** geliştiriyorum. Müşterilere uygulama ve web sitesi yapıyorum, bir yandan da Anadolu Üniversitesi'nde *Yapay Zekâ Destekli Kodlama* programında okuyorum.

🔎 **Junior / yeni mezun pozisyonlara açığım:** AI-LLM geliştirici, mobil (Kotlin/KMP), web, junior yazılım geliştirici. İstanbul'da ofis, hibrit ya da uzaktan çalışabilirim.

---

## 🚀 Öne Çıkan Projeler

### 🧾 [Paynora: Firmanıza Özel Muhasebe Asistanı](https://github.com/ranaaclskn/muhasebe-asistani)
Firma sahiplerinin vergi ve prim ödemelerini, son ödeme tarihlerini, beyannamelerini ve faturalarını Türkçe sorgulayabildiği, **tamamen yerel çalışan** bir yapay zekâ asistanı. BTK Akademi *Yapay Zekâ Çözümleri Geliştirme Kariyer Atölyesi* final projesi; firmalara canlı demo olarak sunuldu.
- **LangGraph** ile niyet yönlendirme: kayıt soruları SQL'e, belge soruları RAG'e, işlemler onay akışına gider
- **Çok adımlı sohbet:** eksik bilgiyi tek tek sorar, özet gösterip onay alır (LangGraph `interrupt` + SQLite checkpoint)
- Rakamları model değil kod hesaplar; her firma yalnız kendi verisini görür
- **RAG:** Chroma + embeddinggemma, kaynak gösteren cevaplar
- **Human-in-the-loop:** e-posta gibi işlemler muhasebeci onayından geçer, **n8n** ile gönderilir
- Yerel model (**Ollama**, qwen2.5), **Streamlit** arayüz, **SQLite**, FastAPI, MCP
- 222 farklı soruyla test edildi

### 🏋️ [FormFit](https://github.com/ranaaclskn/formfit-app)
Kamerayla spor hareketlerinin doğru yapılıp yapılmadığını ölçen, doğru ve yanlış tekrarları sayan **Android ve iOS** uygulaması.
- **Kotlin Multiplatform + Compose Multiplatform**
- Vücut takibi cihaz üzerinde **MediaPipe Pose Landmarker** ile yapılıyor, görüntü telefondan çıkmıyor
- Eklem açılarına, form kurallarına ve tempoya göre tekrar analizi; yanlış tekrarda sebebini gösteriyor
- 8 hareket, hareket rehberi videoları, antrenman geçmişi, birim testleri

### ✨ Magic Wardrobe *(yayına hazırlanıyor)*
Çocukların da güvenle oynayabileceği, sihirli gardıroplu bir giydirme oyunu. Aynı kod **Android ve iOS**'ta çalışıyor.
- **Kotlin Multiplatform + Compose Multiplatform**, canlı animasyonlu karakter
- 100 bölüm, 300 görev; yıldızla açılan eşyalar, bölüm haritası, çıkartma defteri
- Podyum yürüyüşü, dans, kıyafet boyama, hafıza oyunu, evcil hayvan arkadaşlar
- Ses ve müzik kodla sentezleniyor; Türkçe ve İngilizce; mola hatırlatıcı

### 🌿 Otto Peyzaj: Mobil Uygulama ve Web Sitesi *(müşteri projesi)*
Bir peyzaj ve mimarlık firması için web sitesi ve Android/iOS uygulaması.
- 🌐 Site yayında: **[ottopeyzaj.com](https://ottopeyzaj.com)**
- Uygulama içeriği siteden canlı okuyor; siteye eklenen proje ve bitki uygulamada da görünüyor
- **"Bahçemi Tasarla":** müşteri arsasının fotoğrafını çekiyor, ortalama fiyatı görüyor ve bahçesinin nasıl görünebileceğini yapay zekâyla izliyor
- Kotlin Multiplatform, Compose Multiplatform, Ktor, Coil, GitHub Actions

### 💡 Beyazlux Aydınlatma: Kurumsal Web Sitesi *(müşteri projesi)*
Bir aydınlatma firması için ürün kataloğu, proje sayfaları ve teklif formu olan kurumsal site.
- 🌐 Yayında: **[beyazlux.ottopeyzaj1.workers.dev](https://beyazlux.ottopeyzaj1.workers.dev)**
- Saf HTML, CSS, JavaScript; Cloudflare'de yayında

---

## 🛠️ Teknolojiler

**Yapay Zekâ:** LangGraph · LangChain · RAG · Ollama · Chroma · n8n · MCP
**Mobil & Oyun:** Kotlin Multiplatform · Compose Multiplatform · MediaPipe · Ktor
**Web & Backend:** Python · FastAPI · Streamlit · HTML · CSS · JavaScript
**Veri & Araçlar:** SQL · SQLite · Git · GitHub Actions · Cloudflare

---

## 📫 İletişim

- **LinkedIn:** [linkedin.com/in/rana-çalışkan-b137b6342](https://www.linkedin.com/in/rana-%C3%A7al%C4%B1%C5%9Fkan-b137b6342)
- **E-posta:** [caliskanrana2@gmail.com](mailto:caliskanrana2@gmail.com)
