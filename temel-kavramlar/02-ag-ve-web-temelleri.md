# Ağ Temelleri ve Web Temelleri

Burada cihazların birbirleriyle nasıl haberleştiğini ve web uygulamalarının arka planda nasıl çalıştığını kendi anladığım şekliyle not alıyorum. İleride tarama, trafik inceleme ve web zafiyetlerine bakarken buradaki mantık çok işime yarayacak.

---

## 1. Ağ Temelleri

Ağ tarafında işin mantığını kafamda şu parçalarla oturtuyorum:

* **Ağ ve Host:** Cihazların (host) veri alışverişi yapabilmesi için birbirine bağlanması gerekir. Her cihazın ağda bir kimliği/adresi (IP) ve yerel ağda fiziksel bir karşılığı (MAC) bulunur.
* **OSI ve TCP/IP Katmanları:** Verinin uygulamadan çıkıp kablo/havadan karşı tarafa gidene kadar geçtiği katmanları bilmek, sorunun veya saldırının hangi katmanda döndüğünü anlamayı kolaylaştırıyor.
* **IP, Subnet ve Portlar:**
  * **IP Adresi:** Cihazı ağda bulmaya yarıyor.
  * **Port:** Cihazdaki hangi servise/uygulamaya bağlanacağımı gösteriyor (örneğin web trafiği için 80/443, uzaktan bağlantı için 22 gibi).
* **Temel Protokoller:**
  * **DNS:** Alan adını (domain) IP adresine çeviren telefon rehberi gibi çalışıyor.
  * **TCP vs UDP:** TCP bağlantıyı kurar, giden paketin ulaştığını kontrol eder (güvenilir/sıralı); UDP hız odaklıdır, bağlantı kurmadan paketi gönderir.
  * **HTTP / HTTPS:** Tarayıcı ile sunucu arasındaki web trafiği; HTTPS bunun şifrelenmiş hali.

---

## 2. Web Temelleri

Web tarafında zafiyet aramadan önce normalde nasıl işlediğini görmek gerekiyor:

* **İstemci - Sunucu (Client - Server):** Tarayıcı (client) sunucuya bir istek (request) atar, sunucu bunu işleyip yanıt (response) döner.
* **HTTP İstekleri ve Durum Kodları:**
  * `GET` veri istemek, `POST` veri göndermek için temel metotlar.
  * **2xx** işlerin yolunda gittiğini, **3xx** yönlendirmeyi, **4xx** istek/yetki/bulunamama sorununu, **5xx** ise sunucu tarafındaki hatayı gösterir.
* **Temel Yapıtaşları:** Sayfanın iskeleti **HTML**, görünümü **CSS**, etkileşimi ve dinamik davranışları **JavaScript** ile şekilleniyor. Oturum ve kimlik takibinde ise **Cookie**, **Session** ve **Token** mantığı devreye giriyor.

---

## Kendi Çıkarımım
Ağda hangi portun ne işe yaradığını ve webde tarayıcıyla sunucunun nasıl konuştuğunu bilmeden ezbere araç çalıştırmak kör uçuş oluyor. Temel akışı oturttukça loglar ve istekler çok daha anlamlı gelmeye başlıyor.
