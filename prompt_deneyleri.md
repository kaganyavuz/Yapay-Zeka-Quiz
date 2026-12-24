Yapay Zekâ Prompt Deneyleri
1. Deneyin Amacı

Bu deneyin amacı, farklı promptların yapay zekânın spam e-postaları tespit etme başarısını nasıl etkilediğini incelemektir.

Deneyde bir temel prompt ve bir geliştirilmiş prompt kullanılmıştır. Her iki prompt da aynı üç kurgusal e-posta üzerinde denenmiştir.

2. Temel Prompt

İlk olarak yapay zekâya aşağıdaki talimat verilmiştir:

"Aşağıdaki e-postayı incele. Spam olup olmadığını belirle. Spam ise nedenini açıkla."

Bu prompt kısa ve basit bir talimat içermektedir. Yapay zekâdan yalnızca e-postayı sınıflandırması ve nedenini açıklaması istenmiştir.

3. Geliştirilmiş Prompt

İkinci olarak daha ayrıntılı bir talimat hazırlanmıştır:

"Sen bir e-posta güvenlik uzmanısın. Verilen e-postayı dikkatlice incele. Gönderen bilgisi, mesaj içeriği, şüpheli bağlantılar, kişisel bilgi talebi, aciliyet oluşturma ve ödül vaatleri gibi unsurları değerlendir. E-postayı spam veya normal olarak sınıflandır. Kararının gerekçelerini açıkla ve 0-100 arasında bir spam risk skoru ver. Emin olmadığın durumları belirt. Yalnızca e-posta metnine bakarak doğrulanmamış bilgileri kesin gerçek olarak kabul etme."

Bu prompt ile yapay zekâdan daha ayrıntılı inceleme yapması ve kararını gerekçelendirmesi istenmiştir.

4. Deneyde Kullanılan Kurgusal E-postalar
E-posta 1

Konu: Büyük Ödül Kazandınız!

" Tebrikler! 10.000 TL değerinde ödül kazandınız. Ödülünüzü almak için hemen aşağıdaki bağlantıya tıklayın. Kampanya bugün sona eriyor."

E-posta 2

Konu: Proje Toplantısı

"Merhaba, yarın saat 10.00'da proje toplantımız yapılacaktır. Toplantıda proje aşamaları ve yapılacak çalışmalar hakkında konuşacağız. Katılımınızı bekliyoruz."

E-posta 3

Konu: Banka Hesabınız Askıya Alınacak

"Sayın müşterimiz, banka hesabınız güvenlik nedeniyle askıya alınacaktır. Hesabınızı kullanmaya devam etmek için kişisel bilgilerinizi hemen doğrulamanız gerekmektedir."

5. Temel Prompt ile Elde Edilen Sonuçlar

E-posta 1:

Sonuç: Spam

Açıklama: Mesajda ödül kazanıldığı söylenmekte ve kullanıcı hemen bağlantıya tıklamaya yönlendirilmektedir. Bu durum şüpheli görünmektedir.

E-posta 2:

Sonuç: Normal e-posta

Açıklama: Mesajda proje toplantısı hakkında bilgilendirme yapılmaktadır. Şüpheli bir ifade bulunmamaktadır.

E-posta 3:

Sonuç: Spam

Açıklama: Kullanıcıdan kişisel bilgilerini doğrulaması istenmekte ve aciliyet oluşturulmaktadır. Bu durum dolandırıcılık girişimi olabilir.

6. Geliştirilmiş Prompt ile Elde Edilen Sonuçlar

E-posta 1:

Sonuç: Spam

Spam risk skoru: %95

Açıklama: Ödül kazanma vaadi, aciliyet oluşturma ve bağlantıya tıklama isteği şüpheli davranışlardır. E-posta yüksek riskli olarak değerlendirilmiştir.

E-posta 2:

Sonuç: Normal e-posta

Spam risk skoru: %5

Açıklama: E-posta bilgilendirme amacı taşımaktadır. İçeriğinde şüpheli bağlantı, ödül vaadi veya kişisel bilgi talebi bulunmamaktadır.

E-posta 3:

Sonuç: Spam

Spam risk skoru: %98

Açıklama: Banka hesabının askıya alınacağı tehdidiyle kullanıcı üzerinde baskı oluşturulmaktadır. Ayrıca kişisel bilgilerin istenmesi önemli bir risk işaretidir.

Not: Bu skorlar deney kapsamında oluşturulan örnek değerlendirmelerdir. Gerçek bir güvenlik sistemi tarafından doğrulanmış sonuçlar değildir.

7. İki Promptun Karşılaştırılması
Karşılaştırma	Temel prompt	Geliştirilmiş prompt
E-posta 1	Spam	Spam
E-posta 2	Normal	Normal
E-posta 3	Spam	Spam
Açıklama ayrıntısı	Kısa	Daha ayrıntılı
Spam skoru	İstenmiyor	İsteniyor
Risk değerlendirmesi	Sınırlı	Daha kapsamlı
8. Deney Sonuçlarının Değerlendirilmesi

İki prompt ile yapılan değerlendirmelerde üç e-posta için de aynı sınıflandırma sonuçları elde edilmiştir.

Ancak geliştirilmiş prompt, e-postaların neden spam veya normal olarak değerlendirildiğini daha ayrıntılı açıklamıştır.

Temel prompt daha kısa cevaplar verirken geliştirilmiş prompt risk unsurlarını ayrı ayrı incelemiştir.

Bu deney sonucunda daha açık ve ayrıntılı talimatlar vermenin yapay zekâdan alınan cevapların açıklanabilirliğini artırdığı görülmüştür.

Bununla birlikte, daha ayrıntılı bir prompt kullanılması her zaman doğru sonuç alınacağını garanti etmez.
