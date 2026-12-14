# Linux Temelleri ve Ağ Trafiği Analizi

Bu notta Linux komut satırında rahat hareket etme ve ağ üzerindeki paket/trafik akışını okuma mantığını kendi anladığım şekilde topluyorum.

---

## 1. Linux Temelleri

Güvenlik ve sunucu tarafında işlerin büyük kısmı terminalden dönüyor; o yüzden temel kas hafızasını oturtmak şart:

* **Dosya Sistemi ve Gezinme:** Dizin yapısını bilmek (`/` kökü, `/home`, `/etc`, `/var/log`, `/tmp` gibi alanlar), dosya listeleme, taşıma, okuma ve arama komutlarını akıcı kullanmak işin temeli.
* **İzinler ve Kullanıcılar:** Kullanıcı/grup mantığı ve okuma-yazma-çalıştırma (`rwx`) yetkileri sistem güvenliğinde ilk bakılan yerlerden biri.
* **Servisler, Süreçler ve Loglar:** Arkada hangi servislerin çalıştığını, portların neye bağlı olduğunu ve sistem loglarında ne olup bittiğini takip etmek olay analizinde kritik.

---

## 2. Ağ Trafiği Analizi

Ağda sadece "bağlantı var mı" diye bakmak yetmiyor; paketlerin içinde ne konuşulduğunu görmek gerekiyor:

* **Paket ve Akış Mantığı:** Kaynak ve hedef IP/port bilgisi, protokol (TCP, UDP, ICMP, HTTP, DNS vb.) ve bağlantı akışı üzerinden trafiği okumak.
* **Anormal Durumları Yakalama:** Beklenmeyen portlara giden bağlantılar, olağandışı trafik yoğunluğu, garip DNS istekleri veya düz metin geçen hassas bilgiler trafik analizinde ilk dikkat çeken sinyaller.
* **Kendi Çıkarımım:** Linux tarafında dizin/izin/log hakimiyeti ile ağ trafiğini okuyabilme birleştiğinde, bir makinede veya ağda gerçekten ne döndüğünü çok daha net yakalayabiliyorum.
