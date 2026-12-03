# OSINT ile Bilgi Toplama, Kriptoloji Temelleri ve LLM Güvenliği

Burada bilgi toplama yaklaşımını, veriyi koruma mantığını ve yapay zeka/LLM tarafındaki temel güvenlik bakışını kendi anladığım şekilde not alıyorum.

---

## 1. OSINT ile Bilgi Toplama

Saldırı veya analiz öncesinde kamuya açık kaynaklardan iz sürme mantığı:

* **Açık Kaynak İstihbaratı (OSINT):** Sisteme doğrudan dokunmadan internette herkesin görebileceği alan adı, DNS, sosyal medya, kod deposu veya sızdırılmış kayıt gibi verilerden anlamlı bilgi çıkarma süreci.
* **Pasif vs Aktif Bakış:** OSINT ağırlıklı olarak dışarıdaki açık veriye bakmaya dayanıyor; hedef sistemle doğrudan etkileşime girip gürültü çıkarmamak önemli.
* **Kendi Çıkarımım:** İyi bilgi toplamak gereksiz yere her yere tıklamaktan kurtarıyor; doğru ipucunu yakalamak sonraki adımları çok hızlandırıyor.

---

## 2. Kriptoloji Temelleri

Veriyi gizli tutmak, değiştirmeden iletmek ve kimliğini doğrulamak için kullanılan temel yapı:

* **Şifreleme (Encryption):** Okunabilir veriyi (plaintext) anahtar kullanarak anlamsız hale getirme (ciphertext).
  * **Simetrik Şifreleme:** Şifreleme ve çözmede aynı anahtar kullanılıyor; hızlı ama anahtarın güvenli paylaşılması kritik.
  * **Asimetrik Şifreleme:** Public key (açık anahtar) ve private key (özel anahtar) çifti çalışıyor; anahtar değişimi ve kimlik doğrulamada çok kritik.
* **Hashing (Özetleme):** Tek yönlü bir işlem; veriden sabit uzunlukta bir parmak izi üretiyor. Şifre saklama ve dosya bütünlüğü kontrolünde kullanılıyor (şifreleme değil, geri çevrilmek için tasarlanmıyor).
* **Dijital İmza ve Sertifikalar:** Verinin gerçekten ilgili kaynaktan geldiğini ve yolda bozulmadığını doğrulamaya yarıyor.

---

## 3. LLM Güvenliği Temelleri

Büyük dil modellerinin (LLM) uygulamalara bağlanmasıyla ortaya çıkan güvenlik başlıkları:

* **Prompt Injection:** Dışarıdan gelen veya kullanıcı girdisine gizlenen talimatların modelin asıl kurallarını ezmesi ya da istemediği bir aksiyona yönlendirmesi.
* **Veri Sızıntısı ve Hassas Bilgi:** Modele hassas veri, gizli anahtar veya yetkisiz bağlam verilmesinin yaratacağı riskler.
* **Çıktı Güvenliği ve Yetki Sınırı:** Modelin ürettiği metin veya çağrısına doğrudan körü körüne güvenmemek; arka plandaki araç/komut yetkilerini sıkı sınırlandırmak gerekiyor.

---

## Genel Çıkarımım
OSINT dışarıdaki izi gösteriyor, kriptoloji verinin güvenini sağlıyor, LLM güvenliği ise yeni nesil uygulamalarda girdi/yetki sınırlarını korumanın ne kadar kritik olduğunu hatırlatıyor.
