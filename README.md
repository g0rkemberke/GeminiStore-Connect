# Görev 1: Alışveriş Sitesi - Kategoriler

Çalıştığın yerde uzun zamandır kendini işlerine vermiştin. Ara vermeden çalıştığın için de sırtın ağrımaya başladı.
Çalışma saatlerin de belli bir rutine oturmaya başlayınca tekrar spora başladın.

Spor hocan kendine yeni bir iş kurmaya çalışıyor. Yurt dışı alışveriş sitelerindeki ürünler satacak. Senin de yazılımcı olduğunu öğrenince sana bazı sorular sordu. Sen de bunları nasıl yapabileceğini merak ettin.

Kendisi bir alışveriş sitesi yapacak. ürünlerini burada sergileyecek ve amazon gibi siteler üzerinden de satacak.

ilk olarak ürün kategorilerini bir API'den almayı denemek istedin.
Araştırdın ve bir Fake API buldun. Bunun üzerinde çalışarak bir şeyler yapabilirsin.

\`SideBar\` component'i yüklendiğinde https://fakestoreapi.com/products/categories adresinden kategorileri alıp, CategoryList component'ine prop olarak gönderelim ve [ekrandaki](https://i.ibb.co/W3CRd1F/s6d3-task1-design.png) gibi görünmesini sağlayalım.

- İpucu: \`useEffect\` hook'unun 3 farklı kullanımı var. Bunlardan uygun olanı kullanabilirsin.
  🛒 ShopStream-AI: Gemini & FakeStore Integration
  Bu proje, modern bir e-ticaret arayüzünün Google Gemini AI ve FakeStore API kullanılarak inşa edilmiş, tam fonksiyonel bir örneğidir. Proje, bileşenler arası veri iletişimi (State Lifting), asenkron API yönetimi ve dinamik içerik oluşturma konularına odaklanmaktadır.

🚀 Öne Çıkan Özellikler
Dinamik Kategori Yönetimi: SideBar üzerinden seçilen kategoriler, App seviyesinde merkezi olarak yönetilir.

Akıllı Ürün Listeleme: Seçilen kategoriye göre useEffect aracılığıyla API'den dinamik olarak veri çekilir ve listelenir.

Gemini AI Desteği: (Eğer projenin içine dahil ettiysen) Ürün açıklamaları veya asistan hizmeti için Gemini Pro API entegrasyonu.

Profesyonel Hook Yapısı: Veri çekme ve state yönetimi için custom hooks pratikleri uygulanmıştır.

Güvenlik: API anahtarları .env üzerinden yönetilerek güvenlik standartları sağlanmıştır.

🛠️ Teknik Stack
Frontend: React.js (Hooks: useState, useEffect)

State Management: State Lifting (Yukarı Taşıma) ve Props Drilling yönetimi

HTTP Client: Axios

Styling: Modern CSS (Flexbox/Grid)

API: FakeStore API & Google Gemini AI

👨‍💻 Öğrendiklerim ve Kazanımlarım
Bu projeyi geliştirirken;

React'te "Single Source of Truth" (Tek Doğruluk Kaynağı) prensibini uygulayarak karmaşık veri akışlarını yönetmeyi,

Asenkron işlemlerde loading ve error durumlarını kullanıcı deneyimini bozmadan işlemeyi,

Gerçek dünya API'leri ile çalışırken karşılaşılan cors veya data parsing sorunlarını çözmeyi öğrendim.
