# Kurulum
**Bu döküman linux tabanlı işletim sistemleri esas alınarak hazırlanmıştır. Windows'da kurmak için kendi çabalarınızla araştırmanız gerekmektedir. Eğer linux ortamına sahip değilseniz ya da botunuzun SÜREKLİ AKTİF OLARAK çalışmasını istiyorsanız sanal sunucu kullanabilirsiniz. Digitalocean önerdiğim bir firmadır, ayrıca benim referans linkimden kayıt olarak banada yardımda bulunabilirsiniz. (Ayrıca sizde 5 dolar hediye kazanacaksınız. Birinci ay sunucuya para ödemeyeceğiniz anlamına gelir :) ).**

**Referans linkim: https://m.do.co/c/079639130fc5**

Kurulum için önce gereksinimleri yüklemeniz gerekli. Olmaması mümkün değil ancak yinede python2'nin kurulu olduğundan emin olun. Daha sonra sleekxmpp modülü gerekecek onu kurmak için http://sleekxmpp.com/index.html adresini ziyaret edebilirsiniz.

Sisteminizde pip kurulu ise `pip install sleekxmpp` yazarak kurabilirsiniz.

Botumuz artık çalışmak için hazır ama öncelikle ayarlarımızı düzenlememiz lazım. İkinci aşamaya geçebiliriz.

# Ayarlar
Ayarlar aslında çok basit. Hemen config_tr.py dosyasını açıp alanları tek tek kontrol edin. Doldurulması gereken alanlar sadece kullanıcı adı ve şifre kısmı. Diğerleri tamamen opsiyonel. Her kutucuğun yanında ne olduğu yazıyor. Düzenlememiz bittikten sonra config_tr.py dosyasının adını config.py olarak değiştirmeyi unutmayalım!
(Adminlere kendinizide ekleyinki botta bazı komutları kullanmada sorun çıkmasın.)

# Çalıştırma ve Komutlar
Artık 'python lolasistan.py' diyerek botumuzu çalıştırabiliriz. Eğer hiçbir hata almadıysanız ve sistem bağlantı başarılı diyorsa sorun yok demektir. Artık bot'unuz oyun içerisinde aktiftir ve gelen tüm davetleri kabul eder durumdadır.

## Komut Ekleme
Komut eklemek için komut öneki size yeterli olur. Varsayılan olarak '!' ayarladık. Değiştirmediyseniz kullanım şekli:

`!komut vereceği cevap devam edebilir.`

Örneğin:

`!selam Selam, ben bir botum ve size yardımcı olacağım.`

Bu durumda bota **selam** yazan bir kişi **Selam, ben bir botum ve size yardımcı olacağım.** cevabını alacaktır. Ekleyeceğiniz komutlar tek kelime olmak zorunda, ama cevabı istediğiniz kadar uzun olabilir.

## Komut Silme
Komut silmek için '!del komutAdı' şeklinde kullanım mevcuttur. '!del selam' yazarsanız artık **selam** komutu sistemden çıkarılmış olacaktır ve birisi selam yazarsa bot ona bilgim yok diyecektir.

Şuanlık bukadar. Bu komutları sohbet üzerinden bot'a yazacağınızı unutmayın. Admin olduğunuzdan emin olun!