# Linux Terminal Temelleri ve Dosya Yönetimi

Siber güvenlik çalışmalarında (ve özellikle lab/CTF süreçlerinde) terminalde hızlı ve rahat hareket edebilmek için en sık kullandığım temel komutları kendi anladığım şekilde topladım.


## 1. Gezinme ve Konum Bulma

* **`pwd` (Print Working Directory):** Şu an tam olarak hangi klasörde olduğumu gösterir. Kaybolduğumda ilk yazdığım komut.
* **`ls` (List):** Bulunduğum dizindeki dosya ve klasörleri listeler.
  * `ls -la` ile gizli dosyaları (`.` ile başlayanlar) ve izinleri/boyutları detaylı görebilirim.
* **`cd` (Change Directory):** Klasörler arasında geçiş yapmamı sağlar.
  * `cd klasor_adi` → içeri girer
  * `cd ..` → bir üst klasöre çıkar
  * `cd ~` → doğrudan ev (home) dizinine döner


## 2. Dosya ve Klasör İşlemleri

* **`mkdir` (Make Directory):** Yeni klasör oluşturur (`mkdir deneme`).
* **`touch`:** Boş bir dosya oluşturur (`touch not.txt`).
* **`cp` (Copy):** Dosya veya klasör kopyalar (`cp eski.txt yeni.txt`). Klasör kopyalarken `-r` parametresi eklenir.
* **`mv` (Move):** Dosya/klasörü hem başka bir yere taşır hem de adını değiştirir (`mv eski.txt yeni.txt`).
* **`rm` (Remove):** Dosya siler (`rm dosya.txt`). Klasör silmek için `rm -r klasor` kullanılır (geri dönüşüm kutusuna gitmediği için dikkatli olmak şart).


## 3. Dosya İzinleri (`chmod`)

Linux'ta her dosyanın üç farklı kişi grubu için izni vardır: **Sahibi (Owner)**, **Grup (Group)** ve **Diğerleri (Others)**. Her birine verilebilen yetkilerin sayısal karşılıkları ise şöyledir:

* **`4` → Okuma (`r` - read)**
* **`2` → Yazma (`w` - write)**
* **`1` → Çalıştırma (`x` - execute)**

Bu sayılar toplanarak izin verilir:
* **`7` (`4+2+1`)** = Tam yetki (oku, yaz, çalıştır)
* **`6` (`4+2`)** = Oku ve yaz
* **`5` (`4+1`)** = Oku ve çalıştır
* **`4`** = Sadece oku
* **`0`** = Hiçbir yetki yok

**Örnek:**
* `chmod 755 script.sh` → Sahibi her şeyi yapabilir (`7`), grup ve diğerleri sadece okuyup çalıştırabilir (`5`).
* `chmod +x script.sh` → Sayı kullanmadan doğrudan çalıştırma izni ekler.



## Kendi Çıkarımım
Terminalde ustalaşmak bütün komutları ezberlemek değil; konumunu bilmek (`pwd`, `ls`, `cd`), dosyaları rahatça yönetmek ve izin mantığını (`4-2-1` toplamını) kafada netleştirmekle başlıyor.
