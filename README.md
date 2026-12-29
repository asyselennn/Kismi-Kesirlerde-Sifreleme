# Kısmi Kesirlerle Şifreleme

## Proje Hakkında

Bu Python uygulaması Türkçe metinleri aritmetik ifadelerle kodlar ve bu ifadeleri çözerek metni yeniden oluşturur. Kullanıcı, programın ürettiği ifadeleri veya kendi yazdığı işlemleri çözümleyebilir.

Proje eğitim amaçlıdır. Sabit karakter eşleştirmeleri kullandığı için gizlilik sağlamaz.

## Projenin Amacı

- Kısmi kesirlerin metin kodlamada nasıl kullanılabileceğini göstermek.
- İşlem önceliğini ve parantezleri dikkate alan bir ifade çözümleyici geliştirmek.
- Farklı ifadelerin aynı karakteri temsil edebildiğini örneklerle göstermek.
- Kodlama ve çözümleme sırasında Türkçe karakterlerin ve boşlukların korunduğunu test etmek.

## Sistem Mimarisi

Uygulama tek bir Python dosyasında çalışır. Aşağıdaki katmanlar, aynı dosyadaki fonksiyonların ve veri yapılarının sorumluluklarını açıklar.

### 1. Veri Giriş Katmanı

Komut satırı menüsü kullanıcıdan kodlama veya çözümleme işlemini seçmesini ister. Kodlama sırasında `kodla()` küçük harfleri büyütürken Türkçedeki `i → İ` ve `ı → I` ayrımını korur.

### 2. Karakter Eşleştirme Katmanı

`ALFABE` Türk alfabesindeki 29 harfi ve boşluğu içerir. `PAYDALAR` sözlüğü kodlama sırasında karakterin sayısal karşılığını verir. `TABLO` sözlüğü çözümleme sırasında hesaplanan değeri karaktere dönüştürür.

### 3. Matematiksel İşlem Katmanı

`hesapla()` toplama, çıkarma, çarpma ve bölme işlemlerini `ISLEMLER` sözlüğündeki fonksiyonlarla yürütür. `Fraction` sınıfı, kesirlerin değerini ondalık sayılara yuvarlamadan saklar.

### 4. Soyut Sözdizimi Ağacı (AST)

`sifre_coz()`, her ifadeyi `ast.parse()` ile bir sözdizimi ağacına dönüştürür. Ağacın yapısı işlem önceliğini ve parantezleri yansıtır. `hesapla()` ağacı özyinelemeli olarak dolaşır. Yalnızca tam sayıları, tekli artı ve eksi işaretlerini ve dört temel işlemi kabul eder.

### 5. Kodlama Katmanı

`kodla()` metni soldan sağa okur. Her karakter için bir aritmetik ifade üretir ve ifadeleri `|` işaretiyle birleştirir. Metindeki her boşluk da ayrı bir ifadeye dönüşür.

### 6. Çözümleme Katmanı

`coz()` girdiyi `|` işaretinden böler ve her parçayı `sifre_coz()` fonksiyonuna iletir. Girdi yalnızca boşluklarla ayrılmış basit kesirlerden oluşuyorsa kısa yazımı da kabul eder. Fonksiyon, elde edilen karakterleri giriş sırasına göre birleştirir.

### 7. Hata Yönetimi ve Doğrulama Katmanı

Program boş metni, desteklenmeyen karakterleri ve 256 karakteri aşan tekil ifadeleri reddeder. Çözümleme sırasında hatalı parantez, sıfıra bölme veya tabloda bulunmayan bir sonuçla karşılaşırsa işlemi durdurur. Hata mesajında sorunlu ifadenin sıra numarasını gösterir.

## Kullanılan Teknolojiler

| Araç | Görevi |
|---|---|
| Python 3 | Komut satırı uygulamasını çalıştırır. |
| `fractions.Fraction` | Kesirlerle kesin hesaplama yapar. |
| `ast` | İfadeleri sözdizimi ağacına dönüştürür. |
| `operator` | Dört işlem için kullanılan fonksiyonları sağlar. |
| `re` | Girdinin biçimini ve izin verilen karakterleri denetler. |
| `unittest` | Otomatik birim testlerini çalıştırır. |

## Proje Dosyaları

| Dosya | İçerik |
|---|---|
| [kesirler.py](kesirler.py) | Komut satırı menüsü, kodlama ve çözümleme fonksiyonları |
| [test_kesirler.py](test_kesirler.py) | Yedi birim testi |
| [ornekler.md](ornekler.md) | Harf tablosu ve çözümlü örnekler |
| README.md | Proje tanıtımı, mimari ve kullanım kılavuzu |

## Kurulum ve Çalıştırma

Python 3.10 veya daha yeni bir sürüm yeterlidir. Tüm bağımlılıklar Python standart kütüphanesinde bulunur.

Proje klasöründe bir terminal açıp aşağıdaki komutu çalıştırın.

```bash
python kesirler.py
```

Metni kodlamak için `1`, ifadeleri çözmek için `2` seçeneğini kullanın. Program her çalıştırmada bir işlem gerçekleştirir.

## Örnek Uygulama

İlk çalıştırmada `1` seçeneğini seçip `ABC` yazın. Program aşağıdaki çıktıyı üretir.

```text
1/(2*3)+1/3 | 1/(3*4)+1/4 | 1/(4*5)+1/5
```

Programı yeniden çalıştırın. Bu kez `2` seçeneğini seçip yukarıdaki satırı yapıştırın. Çıktı aşağıdaki gibi olur.

```text
ABC
```

## Test ve Doğrulama

Proje klasöründe testleri çalıştırın.

```bash
python -m unittest -v
```

| Test kapsamı | Sonuç |
|---|---|
| Temel karakter eşleştirme | Başarılı |
| İşlem önceliği ve parantezler | Başarılı |
| Tüm harflerin ve boşluğun kodlanıp geri okunması | Başarılı |
| Türkçe küçük ve büyük harf dönüşümleri | Başarılı |
| Geçersiz ifadelerin reddedilmesi | Başarılı |
| Desteklenmeyen karakterlerin reddedilmesi | Başarılı |
| Eşdeğer kesirlerin aynı harfe dönüşmesi | Başarılı |

## Araştırma Kapsamı ve Sınırlılıklar

Uygulama sabit bir eşleştirme kullanır ve gizli anahtar gerektirmez. Aynı metin her çalıştırmada aynı çıktıyı üretir. Kişisel bilgileri, parolaları veya hassas verileri korumak için kullanılmamalıdır.

Kodlama yalnızca Türk alfabesindeki harfleri ve boşluğu destekler. Çözümleme sonucunda bütün harfler büyük yazılır. Özgün metindeki büyük ve küçük harf ayrımı korunmaz.

## Gelecek Çalışmalar

- İşlem adımlarını ve sözdizimi ağacını grafik arayüzde göstermek.
- Noktalama işaretleri, rakamlar ve farklı alfabeler için destek eklemek.
- Uzun metinlerde işlem süresini ve bellek kullanımını ölçmek.
- Hatalı girdilere yönelik testleri genişletmek.

## Proje Bilgileri

| Alan | Bilgi |
|---|---|
| Geliştirici | Aydan Selen Yılmaz |
| Proje yılı | 2026 |
| Proje türü | Matematik ve bilgisayar bilimleri araştırma projesi |
| Programlama dili | Python |
| Araştırma alanları | Matematiksel modelleme, algoritma tasarımı ve veri kodlama |
