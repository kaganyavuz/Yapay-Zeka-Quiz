Spam Tespit Sistemi Olasılık Hesaplamaları
1. Sistemin Amacı

Bu sistemin amacı, gelen e-postaları inceleyerek istenmeyen (spam) e-postaları tespit etmek ve normal e-postalardan ayırmaktır. Böylece kullanıcıların gereksiz veya zararlı olabilecek e-postalardan korunmasına yardımcı olur.

2. Sistemin Girdileri ve Çıktıları

Girdiler:

E-postanın içeriği.
Gönderen bilgisi.
E-postadaki bağlantılar.
Şüpheli kelimeler ve ifadeler.
Kişisel bilgi veya şifre talebi.

Çıktılar:

Spam olarak sınıflandırma.
Normal e-posta olarak sınıflandırma.
Spam skoru oluşturma.
3. Sistemin Hatalı Kararları

Sistem iki farklı şekilde hata yapabilir:

Yanlış pozitif: Normal bir e-postanın spam olarak işaretlenmesidir. Örneğin, üniversiteden gelen önemli bir duyurunun spam klasörüne gönderilmesi.
Yanlış negatif: Gerçek bir spam e-postanın normal e-posta olarak işaretlenmesidir. Örneğin, sahte ödül mesajının gelen kutusuna düşmesi.
4. Verilen Veriler

Sistemin 200 e-posta üzerinde yaptığı incelemenin sonuçları aşağıdaki gibidir:

E-posta türü	Spam işaretlenen	Spam işaretlenmeyen	Toplam
Gerçek spam	30	10	40
Normal e-posta	16	144	160
Toplam	46	154	200
5. Olasılık Hesaplamaları
Soru 1: Rastgele seçilen bir e-postanın spam olma olasılığı

Gerçek spam e-posta sayısı 40, toplam e-posta sayısı 200'dür.

Formül:

P(Spam) = Gerçek spam sayısı / Toplam e-posta sayısı

İşlem:

P(Spam) = 40 / 200 = 0,20

Sonuç: %20

Rastgele seçilen bir e-postanın spam olma olasılığı %20'dir.

Soru 2: Gerçek bir spam e-postanın sistem tarafından spam olarak işaretlenme olasılığı

Spam olan toplam 40 e-postanın 30 tanesi sistem tarafından doğru şekilde spam olarak işaretlenmiştir.

Formül:

P(Spam işaretleme | Gerçek spam) = Doğru tespit edilen spam / Gerçek spam sayısı

İşlem:

P = 30 / 40 = 0,75

Sonuç: %75

Sistem gerçek spam e-postaların %75'ini doğru şekilde tespit etmektedir.

Soru 3: Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı

Toplam 160 normal e-postanın 16 tanesi yanlışlıkla spam olarak işaretlenmiştir.

Formül:

P(Yanlış spam işaretleme | Normal e-posta) = Yanlış işaretlenen normal e-posta / Toplam normal e-posta

İşlem:

P = 16 / 160 = 0,10

Sonuç: %10

Normal bir e-postanın yanlışlıkla spam olarak işaretlenme olasılığı %10'dur.

Soru 4: Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı

Sistem toplam 46 e-postayı spam olarak işaretlemiştir. Bunların 30 tanesi gerçekten spamdir.

Formül:

P(Gerçek spam | Spam işaretlenen) = Doğru tespit edilen spam / Spam işaretlenen toplam e-posta

İşlem:

P = 30 / 46 = 0,6522

Sonuç: %65,22

Spam olarak işaretlenen bir e-postanın gerçekten spam olma olasılığı yaklaşık %65,22'dir.

6. Genel Değerlendirme

Yapılan hesaplamalara göre sistem gerçek spam e-postaların %75'ini tespit edebilmektedir. Ancak normal e-postaların %10'unu yanlışlıkla spam olarak işaretlemektedir.

Spam olarak işaretlenen e-postaların yalnızca yaklaşık %65,22'sinin gerçekten spam olması, sistemin bazı yanlış kararlar verdiğini göstermektedir.

Bu nedenle spam tespit sistemlerinde doğruluk oranını artırmak ve önemli e-postaların kaybolmasını önlemek için sistemin düzenli olarak kontrol edilmesi gerekmektedir.
