# Cross-site Scripting (XSS)

Bu notta web uygulamalarında kullanıcı girdisinin tarayıcı tarafında çalıştırılmasıyla ortaya çıkan XSS zafiyetinin mantığını kendi anladığım şekilde özetliyorum.

---

## Temel Mantık

XSS'in özü, sunucunun veya uygulamanın kullanıcıdan gelen veriyi yeterince filtrelemeden/encode etmeden tarayıcıya geri basması ve tarayıcının bunu normal sayfa kodu (`JavaScript`) gibi yorumlamasına dayanıyor:

* **Reflected (Yansıtılan) XSS:** Girdi istekle birlikte sunucuya gider ve anlık yanıtta tarayıcıya yansır; genellikle dışarıdan kurbanın tıklayacağı bağlantılar üzerinden tetiklenir.
* **Stored (Kalıcı) XSS:** Girdi veritabanına veya kalıcı bir alana kaydedilir; o sayfayı açan her kullanıcıda otomatik olarak çalışır. Etkisi daha geniş olur.
* **DOM-based XSS:** Zafiyet sunucu yanıtından ziyade tarayıcıdaki JavaScript'in güvensiz kaynaklardan veri okuyup DOM'u doğrudan güncellemesinden kaynaklanır.

---

## İnceleme ve Savunma Bakışı

* **Girdi Nerede Kullanılıyor?** Parametrenin HTML gövdesine mi, attribute içine mi yoksa bir script bloğuna mı düştüğünü görmek test ve kaçış mantığını değiştiriyor.
* **Kontrollü Doğrulama:** Amaç rastgele payload basmak değil, girdinin bağlamını anlayıp çıktı kodlama (`output encoding`) ve içerik güvenlik politikaları (`CSP`) gibi önlemlerin nerede eksik kaldığını görmek.

---

## Kendi Çıkarımım
Frontend'de kodun nasıl çalıştığını bilmek XSS'te büyük avantaj sağlıyor; çünkü zafiyetin doğduğu yer tam olarak "veri mi, komut/script mi?" ayrımının bulanıklaştığı nokta.
