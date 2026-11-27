# ♔ Dijital Oyun Zirvesi 2026 | Satranç Turnuva Konsepti

**OSTİM Teknik Üniversitesi - Bilişim Teknolojileri Meslek Yüksekokulu (BTMYO)** kapsamında **BTO 125 Web Teknolojileri ve Uygulamaları** dersi ara sınav projesi olarak geliştirilmiş, satranç turnuva masası temalı etkinlik tanıtım ve katılımcı kayıt arayüzüdür[cite: 1, 2].

## 🎯 Proje Amacı ve Konsept
**28 Aralık 2026** tarihinde düzenlenecek olan **Dijital Oyun Zirvesi 2026** etkinliği için katılımcıların program akışını cebirsel satranç notasyonu eşliğinde inceleyebileceği ve kayıt olabileceği, tamamen saf **HTML5** ve **CSS3** (JavaScript kullanılmadan) ile kodlanmış etkileşimli bir web bileşenidir[cite: 2].

## ✨ Öne Çıkan Özellikler
- **Saf CSS Arka Plan Animasyonları (`@keyframes`):** Satranç taşlarının (At, Fil, Kale, Vezir, Şah, Piyon) klasik açılış hamlelerini (İtalyan Açılışı - C50) canlandıran katmanlı arka plan animasyonları.
- **8x8 Mini Satranç Tahtası ve Dijital Turnuva Saati:** Etkinlik başlangıç (`10:00`) ve bitiş (`15:00`) saatlerini gösteren nabız animasyonlu dijital turnuva saati ile açılış pozisyonu görselleştirmesi.
- **Cebirsel Notasyonlu Etkinlik Programı:** Günlük 3 ana oturumu (`1. e4`, `2. Af3`, `3. 0-0`) hamle sıralaması, saat etiketleri ve oturum detaylarıyla sunan semantik veri tablosu[cite: 2].
- **JavaScript'siz Etkileşimli Kayıt Formu:**
  - HTML5 `required` doğrulaması ve `method="POST"` form yapısı[cite: 2].
  - Satranç taşlarıyla (Piyon: Öğrenci, At: Geliştirici, Şah: Akademisyen) özelleştirilmiş tekli seçim (`radio`) kartları.
  - Tüm zorunlu alanlar doldurulduğunda (`:valid`) aktifleşen ve tıklandığında saf CSS (`:checked`) ile açılan **"✓ Kayıt Başarılı!"** onay penceresi.
- **Responsive (Duyarlı) Tasarım:** Flexbox ve Grid mimarisiyle masaüstü ve mobil cihaz ekranlarına uyumlu esnek yerleşim[cite: 2].

## 🛠️ Kullanılan Teknolojiler
- **HTML5:** Semantik belge iskeleti (`header`, `main`, `section`, `table`, `form`, `footer`)[cite: 2].
- **CSS3:** Evrensel kutu modeli (`border-box`), Flexbox & CSS Grid, özel değişken/gradyan katmanları, `@keyframes` animasyonları, `:valid` / `:checked` / `:focus` / `:hover` sözde sınıfları ve medya sorguları (`@media`)[cite: 2].

## 📁 Dosya Yapısı
```text
├── index.html   # Semantik sayfa iskeleti, etkinlik tablosu ve kayıt formu
├── style.css    # Kutu modeli, satranç masası tasarımı ve CSS animasyonları
└── README.md    # Proje dokümantasyonu
