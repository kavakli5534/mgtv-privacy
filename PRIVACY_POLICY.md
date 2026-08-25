# M&G TV Gizlilik Politikası

Son güncelleme: 25 Ağustos 2026

M&G TV, Google TV ve Android TV için kullanıcının kendi IPTV kaynaklarını oynatan bir istemcidir. Uygulama kanal, film veya dizi hizmeti sağlamaz.

## İşlenen veriler

- Kullanıcının eklediği IPTV sunucu adresi, kullanıcı adı, parola, M3U/XMLTV adresleri, kanal kataloğu, favoriler ve izleme geçmişi cihazdaki SQLCipher veritabanında şifreli tutulur.
- IPTV istekleri doğrudan kullanıcının seçtiği IPTV sağlayıcısına gönderilir. Bu sağlayıcının veri işlemesinden sağlayıcının kendi politikası sorumludur.
- Deneme ve Premium doğrulaması için rastgeleleştirilmiş/tek yönlü cihaz kimliği özeti, anonim oturum kimliği, uygulama paket ve ürün kimliği ile Google Play satın alma tokenı Supabase tabanlı doğrulama hizmetine gönderilir.
- Ödeme kartı veya banka bilgileri M&G TV tarafından görülmez ve saklanmaz; ödeme Google Play tarafından işlenir.
- Uygulama reklam kimliği toplamaz ve kullanıcı verilerini reklam veya satış amacıyla üçüncü taraflara aktarmaz.

## Saklama ve güvenlik

Cihaz verileri Android Keystore ile korunan AES-256 anahtar ve SQLCipher kullanılarak şifrelenir. Premium hizmetindeki anonim kurulum ve satın alma kayıtları dolandırıcılığı önlemek, satın almayı geri yüklemek ve abonelik durumunu doğrulamak için gerektiği sürece saklanır.

## Veri silme talebi ve kullanıcı seçenekleri

1. Belirli bir IPTV kaynağını ve ona ait kataloğu silmek için uygulamada Ayarlar > IPTV Kaynakları bölümünden kaynağı silin.
2. Tüm yerel verileri silmek için Android ayarlarından M&G TV uygulama verilerini temizleyin veya uygulamayı kaldırın.
3. Sunucudaki anonim Premium kurulum kaydının silinmesini istemek için M&G TV'nin Google Play mağaza sayfasındaki geliştirici iletişim adresine “M&G TV veri silme talebi” başlığıyla başvurun. Talebin doğru anonim kayıtla eşleştirilebilmesi için uygulamada gösterilen cihaz/kurulum kimliği özeti istenebilir; IPTV parolanızı veya Google Play satın alma tokenınızı göndermeyin.

Talep doğrulandıktan sonra anonim Premium kurulum ilişkisi silinir. Satın alma, iade, dolandırıcılığı önleme veya yasal yükümlülükler için tutulması gereken işlem kayıtları yalnız gerekli oldukları süre boyunca saklanabilir. Google Play tarafından tutulan satın alma kayıtları Google'ın kendi saklama politikasına tabidir.

## Hizmet sağlayıcılar

- Google Play: uygulama dağıtımı, satın alma ve abonelik yönetimi.
- Supabase: anonim Premium oturumu, deneme süresi ve satın alma doğrulaması.
- Kullanıcının seçtiği IPTV sağlayıcısı: oynatma listesi, yayın ve EPG içeriği.

Bu politika uygulamanın veri davranışı değiştiğinde güncellenir.
