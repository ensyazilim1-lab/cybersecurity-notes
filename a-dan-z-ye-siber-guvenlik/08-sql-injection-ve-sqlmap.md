# SQL Injection ve SQLMap Kullanımı

Bu notta veritabanı sorgularına kullanıcı girdisinin müdahale edebilmesiyle oluşan SQL Injection mantığını ve otomatik tespit/sömürü süreçlerinde SQLMap'in rolünü kendi anladığım şekilde topluyorum.

---

## 1. SQL Injection Mantığı

Uygulama kullanıcıdan aldığı veriyi doğrudan SQL sorgusunu birleştirmek için kullandığında, girdi sorgunun yapısını bozup veritabanına farklı bir komut işletebiliyor:

* **Girdi ve Sorgu Ayrımı:** Parametrenin tırnak/sözdizimi sınırını aşarak sorgunun mantığını değiştirip değiştirmediğini gözlemlemek ilk adım.
* **Zafiyet Türleri:** Çıktının doğrudan ekranda göründüğü durumlar, tek tek satır/kolon çıkarılan yapılar ve doğrudan çıktı vermeyip davranış/zaman/hata sinyallerinden anlaşılan **blind** senaryolar farklı yaklaşımlar gerektiriyor.
* **Laboratuvar Yaklaşımı:** Pratik laboratuvarlarda doğrudan çözüm ezberlemek yerine önce istek/parametre davranışını anlamak, sorgunun nasıl kırıldığını görmek ve ardından temizlemek/doğrulamak en kalıcı yöntemi veriyor.

---

## 2. SQLMap Kullanımı

Manuel denemelerin uzun veya zahmetli olduğu noktalarda hedef parametreyi test etmek ve veritabanı yapısını analiz etmek için kullanılan otomatik araç:

* **Ne Zaman İşe Yarıyor?** Şüphelenilen isteği (örneğin Burp'ten alınan ham isteği) besleyerek parametrenin gerçekten SQLi'ye açık olup olmadığını doğrulamak, veritabanı türünü tespit etmek ve adım adım yapı/veri keşfi yapmakta hız kazandırıyor.
* **Dikkat Edilmesi Gerekenler:** Otomatik aracın ne yaptığını bilmeden körü körüne çalıştırmak hem hedefi yorabiliyor hem de alttaki SQL mantığını kaçırmana neden olabiliyor. Önce manuel mantığı kavramak, sonra SQLMap ile hızlanmak en sağlıklısı.

---

## Kendi Çıkarımım
SQL sorgusunun nasıl kurgulandığını kafada canlandırabildiğinde SQL injection artık "sihirli payload" gibi görünmüyor; doğrudan birleştirilmiş string ve yetki/filtre eksikliği haline geliyor.
