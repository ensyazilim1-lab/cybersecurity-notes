# Siber Güvenliğe Giriş, Red/Blue/Purple, Kill Chain ve Olay Müdahale

Buraya ilk haftalarda oturtmaya çalıştığım temel çerçeveyi kendi anladığım şekliyle not alıyorum. Kavramları ezberlemekten ziyade olayların nasıl işlediğini kafamda netleştirmek için tuttuğum özet.

---

## 1. Siber Güvenlikte Temel Mantık (CIA ve Risk)

Güvenlik tarafında işin özü üç ana ayağa dayanıyor:

* **Gizlilik (Confidentiality):** Veriyi sadece görmesi gereken kişi veya sistem görebilmeli. Şifreleme ve yetki kontrolü buranın işi.
* **Bütünlük (Integrity):** Veri yolda veya sistemde kurcalanmamış, bozulmamış olmalı. Hash ve imzalar burada devreye giriyor.
* **Erişilebilirlik (Availability):** Sistem ve veriye gerektiğinde ulaşılabilmeli. Sistem çökerse veya erişim kesilirse güvenlik de aksamış oluyor.

Bir de şu üçlü birbirine bağlı çalışıyor: **Zafiyet** sistemdeki açık, **tehdit** bu açığı kullanabilecek durum/kişi, **risk** ise bunun gerçekleşme ihtimali ve vereceği zarar.

---

## 2. Red Team, Blue Team ve Purple Team

Sahada işler kabaca şöyle ayrılıyor:

* **Red Team:** Saldırgan gibi düşünüp sistemdeki açıkları bulmaya ve sızma senaryolarını denemeye odaklanan taraf (pentest, zafiyet sömürme).
* **Blue Team:** İçeriyi izleyen, alarm ve loglara bakan, saldırıyı yakalayıp durdurmaya çalışan savunma tarafı (SOC, log analizi, müdahale).
* **Purple Team:** İkisinin kopuk kalmadığı ortak çalışma hali. Saldırı simülasyonu yapılıyor, savunma neyi kaçırdı bakılıyor ve kurallar buna göre güncelleniyor.

---

## 3. Cyber Kill Chain (Saldırı Nasıl İlerliyor?)

Bir saldırının baştan sona izlediği adımları şöyle kafamda sıralıyorum:

1. **Keşif (Reconnaissance):** Hedef hakkında bilgi toplama, açık port/servis ve ayak izi bakma.
2. **Silahlandırma (Weaponization):** Bulunan açığa uygun zararlı paket veya exploit hazırlama.
3. **Teslimat (Delivery):** Hazırlanan zararlının hedefe ulaştırılması (mail, link, dosya vb.).
4. **Sömürü (Exploitation):** Zafiyeti tetikleyip içeride kod çalıştırma.
5. **Kurulum (Installation):** İçeride kalıcı olmak (persistence) için arka kapı veya servis bırakma.
6. **Komuta ve Kontrol (C2):** Ele geçen makinenin dışarıdaki kontrol sunucusuyla konuşması.
7. **Eyleme Geçme (Actions on Objectives):** Asıl hedefin yapılması (veri çekme, fidye yazılımı, sistemi bozma).

---

## 4. Olay Müdahale (Incident Response)

Bir şeylerin ters gittiği fark edildiğinde rastgele hareket etmemek için izlenen sıra:

* **Hazırlık:** Olay olmadan önce logları toplamak, izleme araçlarını kurmak ve kimin ne yapacağını netleştirmek.
* **Tespit ve Analiz:** Uyarı ve loglara bakıp gerçekten bir saldırı mı var, ne kadar yayılmış anlamak.
* **Sınırlama, Temizleme ve Kurtarma:** Önce zararın yayılmasını kesmek (izole etmek), sonra zararlıyı ve kalıntılarını temizlemek, en son temiz yedeklerden sistemi toparlayıp geri açmak.
* **Olay Sonrası:** İş bittikten sonra *"Nerede geç kaldık, neleri düzeltebiliriz?"* diye masaya yatırıp savunmayı güncellemek.

---

## Kendi Çıkarımım
Saldırganın hangi adımlardan geçtiğini bilmek, savunmada hangi loga ve hangi aşamaya odaklanacağımı netleştiriyor. Olay müdahale de panikle müdahale etmek yerine sırayla temizlemeyi sağlıyor.
