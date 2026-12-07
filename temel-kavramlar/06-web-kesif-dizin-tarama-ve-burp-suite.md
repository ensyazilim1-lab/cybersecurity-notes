# Web Uygulamalarında Bilgi Toplama, Dizin Tarama ve Burp Suite

Web uygulamalarını test ederken körlemesine saldırmak yerine önce yapıyı tanımak, gizli yolları bulmak ve trafiği araya girip incelemek gerekiyor. Bu notta o akışı özetliyorum.

---

## 1. Web Uygulamalarında Bilgi Toplama

Hedef web uygulamasının haritasını çıkarma adımı:

* **Teknoloji ve Altyapı Tespiti:** Sitenin hangi sunucu yazılımını, hangi dili/framework'ü veya CMS'i kullandığını anlamak (HTTP response header'ları, sayfa kaynağı, `robots.txt`, `sitemap.xml` gibi dosyalar ilk ipuçlarını veriyor).
* **Subdomain ve Giriş Noktaları:** Ana alan adına bağlı alt alan adlarını, formları, parametreleri ve API uç noktalarını belirlemek saldırı yüzeyini netleştiriyor.

---

## 2. Dizin Tarama (Directory Enumeration)

Menülerde veya bağlantılarda doğrudan görünmeyen ama sunucuda duran dosya ve klasörleri bulma yöntemi:

* **Mantığı:** Elimizdeki kelime listelerini (wordlist) hedef URL'in sonuna tek tek deneyip sunucunun döndüğü **HTTP durum kodlarına** (200, 301/302, 403 gibi) bakarak yönetim panelleri, yedek dosyalar veya unutulmuş dizinleri yakalamak.
* **Dikkat Edilmesi Gerekenler:** Doğru wordlist seçmek, uzantılara (`.php`, `.bak`, `.txt`, `.zip` vb.) göre filtreleme yapmak ve sunucuyu kilitlemeyecek hızda tarama atmak önemli.

---

## 3. Burp Suite Kullanımı

Tarayıcı ile sunucu arasındaki trafiğin arasına girip (**Proxy**) istekleri yakalama, okuma ve değiştirme aracı:

* **Proxy (Intercept & HTTP History):** Tarayıcıdan çıkan her isteği sunucuya gitmeden önce durdurup parametreleri, header'ları ve cookie'leri görebiliyorum; geçmiş sekmesinden tüm trafik akışını geriye dönük inceleyebiliyorum.
* **Repeater:** Yakaladığım tek bir isteği alıp üzerindeki parametreleri veya metodu değiştirerek sunucuya tekrar tekrar göndermeye ve sunucunun nasıl tepki verdiğini test etmeye yarıyor.
* **Intruder / Decoder:** Tekrarlı denemeler/fuzzing işlemleri ve Base64/URL gibi kodlanmış verileri hızlıca çözüp okumak için el altında duran modüller.

---

## Kendi Çıkarımım
Bilgi toplama ile uygulamanın ne olduğunu anlıyorum, dizin tarama ile görünmeyen kapıları buluyorum, Burp Suite ile de o kapılardan geçen trafiği yakalayıp istediğim gibi test ediyorum. Üçü birleşince web analizinin omurgası oluşuyor.
