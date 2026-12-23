# Ekip şifre kasası rehberi

Bir yazılım şirketi için şifre kasası kurarken edindiğim deneyimle hazırladığım rehber. İki amacı var: Herkes işine yarayan hesabı kolayca bulsun, çalınan bir şifre diğer hesapları açmasın. Tabloları kendi hesaplarınıza göre doldurun.

Rehber belirli bir programa bağlı değil. Bitwarden ya da 1Password gibi hazır hizmetlerle veya kendi sunucunuzda çalışan [Vaultwarden](https://github.com/dani-garcia/vaultwarden) ile uygulanabilir.

## 1. Hesap tablosu

| Hesap | Ne işe yarıyor | Kim girebiliyor | İkinci adım | Kod nereye geliyor | Ele geçerse ne açılır | Öncelik |
|---|---|---|---|---|---|---|
| Alan adı | Site ve e-posta | Sahipler | Fiziksel anahtar | Yok | E-posta, site | 1 |
| Kod deposu | Uygulamanın kodu | Sahipler, geliştiriciler | Geçiş anahtarı | Yok | Uygulama kodu, sunucu | 1 |
| Sosyal medya | Duyurular | Pazarlama | Doğrulama uygulaması | Uygulama | Marka hesabı | 2 |

Doldurduğunuz tabloyu herkese açık bir yerde tutmayın. Saldırgana yol gösterir.

## 2. Bölümler ve yetkiler

| Bölüm | İçerik | Kim görür |
|---|---|---|
| Yönetim | Ödeme, alan adı, sunucu | Sahipler |
| Ürün | İmza ve anahtar dosyaları | Yayını yapanlar |
| Pazarlama | Sosyal medya, reklam | Pazarlama |
| Ekip | Deneme hesapları, ortak araçlar | Herkes |

| Sahibin ekranı | Üyenin ekranı |
|---|---|
| ![Sahip bütün bölümleri görüyor](gorseller/ekran/sahip-liste.png) | ![Üye yalnız Ekip bölümünü görüyor](gorseller/ekran/uye-liste.png) |

## 3. Kayıtlar ve ekip

- Her kaydın notuna hesabın ne işe yaradığını ve giriş kodunun nereye geldiğini yazın.
- En üste ilk kez girenler için kısa bir kılavuz koyun.
- Yeni üye davetle gelsin, iki aşamalı girişi açsın, yalnız kendi bölümünü görsün.
- Ayrılan üyenin erişimini aynı gün kapatın, gördüğü şifreleri değiştirin.

## 4. Tehditler ve önlemler

| Tehdit | Ne olur | Önlem |
|---|---|---|
| Bilgi çalan zararlı yazılım | Tarayıcıdaki şifreler ve oturumlar kopyalanır | Şifreleri kasaya taşı, tarayıcı kaydını kapat, cihazı güncel tut |
| Sahte giriş sayfası | Şifre ve kod o an kullanılır | Geçiş anahtarı ya da fiziksel anahtar, kasa eklentisiyle doldurma |
| Başka siteden sızan şifre | Aynı şifre diğer hesaplarda denenir | Her hesaba farklı şifre |
| Ortak e-posta kutusu | Yenileme bağlantısı ve kodlar okunur | Yönetim hesaplarını ortak kutudan ayır |
| Ayrılan çalışan | Eski erişimle girilir | Aynı gün erişimi kapat, gördüğü şifreleri değiştir |
| Tek sahip | Telefon kaybolursa kasa açılmaz | En az iki sahip, kâğıtta kurtarma kodu |

## 5. Kasanın güvenliği

- [ ] Ana parola uzun ve başka yerde kullanılmıyor.
- [ ] Bütün üyelerde iki aşamalı giriş açık.
- [ ] Dışarıdan kayıt kapalı, üyeler davetle geliyor.
- [ ] Yeni üyenin kimliği başka bir kanaldan doğrulanıyor.
- [ ] Kasanın kurtarma kodu kasanın dışında, kâğıtta.
- [ ] Kendi sunucunuzdaysa güncellemeleri takip eden biri var.

## 6. Şifre sızarsa ilk saat

1. Hesaptaki bütün oturumları kapat.
2. Şifreyi temiz bir cihazdan değiştir, iki aşamalı girişi yenile.
3. E-posta yönlendirme kurallarını, bağlı uygulamaları ve erişim anahtarlarını kontrol et.
4. Giriş kayıtlarını sakla ve incele.
5. Hesap tablosundan bağlı hesapları bul, aynı adımları uygula.
6. Kişisel veri etkilendiyse bildirim yükümlülüğünü hukukçuyla değerlendir.

## 7. Yedek

- [ ] Yedek şifreli ve otomatik.
- [ ] Bir kopya sunucunun bulunduğu hesabın dışında.
- [ ] Yedekten geri dönüş denendi.
- [ ] Anahtar dosyalarını ikinci bir kişi indirip açtı.

## Yazının tamamı

Yaptığım kurulumu [Medium'da](https://medium.com/p/723d14a84111) anlattım.
