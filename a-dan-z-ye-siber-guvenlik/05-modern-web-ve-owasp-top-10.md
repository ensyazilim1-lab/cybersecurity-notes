# Modern Web Nasıl Çalışır ve OWASP Top 10 (2025)

Bu notta modern web uygulamalarının arka planda nasıl işlediğini ve web tarafında en sık karşılaşılan kritik zafiyet kategorilerini kendi anladığım şekilde topluyorum.

---

## 1. Modern Web Nasıl Çalışır?

Eskiden statik sayfalar dönen web uygulamaları artık çok katmanlı ve dinamik çalışıyor:

* **Frontend ve Backend Ayrımı:** Tarayıcıda gördüğümüz arayüz (HTML, CSS, JS / SPA yapıları) arka plandaki sunucu ve veritabanıyla genellikle **API**'ler (REST, GraphQL vb.) ve **JSON** formatı üzerinden haberleşiyor.
* **Kimlik ve Oturum Yönetimi:** Kullanıcının kim olduğunu doğrulamak ve oturumu sürdürmek için **Cookie**, **Session** ve **JWT (Token)** gibi yapılar kullanılıyor. Buradaki en ufak bir yetki veya doğrulama hatası doğrudan güvenlik açığına dönüşüyor.
* **Kendi Çıkarımım:** Modern webde veri sadece sayfada görünenden ibaret değil; arka planda giden API isteklerini ve parametreleri görmek işin asıl mutfağını gösteriyor.

---

## 2. OWASP Top 10 (2025)

Web uygulamalarında en kritik ve yaygın riskleri sınıflandıran standart liste. Zafiyetlere bakarken kafamda ana başlıkları şöyle grupluyorum:

* **Erişim Kontrolü ve Kimlik Doğrulama Hataları (Broken Access Control, Authentication):** Kullanıcının yetkisi olmayan verilere veya başkasının hesabına erişebilmesi (örneğin IDOR gibi yetki atlama durumları).
* **Enjeksiyon (Injection) Zafiyetleri:** Kullanıcıdan alınan girdinin filtrelenmeden komut veya sorgu olarak işlenmesi (SQL Injection, XSS, Command Injection vb.).
* **Güvenlik Yapılandırma Hataları ve Bileşen Riskleri (Security Misconfiguration, Vulnerable Components):** Varsayılan şifreler, açık bırakılan hata mesajları, gereksiz servisler veya güncel olmayan/zafiyetli kütüphane kullanımı.
* **Tasarım ve Veri Bütünlüğü Sorunları (Insecure Design, Cryptographic Failures, SSRF vb.):** Verinin şifresiz taşınması/saklanması veya sunucunun istenmeyen adreslere istek atmaya zorlanması.

---

## Genel Çıkarımım
OWASP Top 10'u ezberlemekten ziyade her başlığın arkasındaki temel soruyu sormak önemli: *"Uygulama kullanıcıdan gelen veriye fazla mı güveniyor, yoksa yetki kontrolünü mü atlıyor?"*
