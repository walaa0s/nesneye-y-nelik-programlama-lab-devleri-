# nesneye-y-nelik-programlama-lab-devleri-
### Akıllı Ev Otomasyon Sistemi (C#)

## Projenin Amacı
Evdeki lamba, klima ve güvenlik sistemi gibi cihazların tek bir konsol uygulaması üzerinden yönetilmesini, otomasyon senaryolarının çalıştırılmasını ve yapılan işlemlerin kalıcı olarak dosyaya kaydedilmesini sağlamaktır.

## Temel Özellikler
- Cihaz ekleme, listeleme, açma ve kapatma
- Lamba parlaklığı (%0-%100) ve klima sıcaklığı (16°C-30°C) ayarlama
- Hazır otomasyon senaryoları (Evden Çıkış ve Eve Dönüş)
- Tüm işlemlerin `islem_gecmisi.txt` dosyasına kaydedilmesi ve okunması
- Hatalı kullanıcı girişlerinde programın kapanmasını önleyen `try-catch` hata yönetimi

## Kullanılan OOP Kavramları
- **Soyutlama (Abstraction):** `Cihaz` soyut (`abstract`) sınıfı ile temel cihaz özellikleri tanımlandı.
- **Kalıtım (Inheritance):** `Lamba`, `Klima` ve `GuvenlikSistemi` sınıfları `Cihaz` sınıfından miras aldı.
- **Çok Biçimlilik (Polymorphism):** `Ayarla()` ve `DurumBilgisi()` metotları alt sınıflarda `override` edilerek özelleştirildi.

## Kullanılan SOLID Prensipleri
- **Tek Sorumluluk (SRP):** Dosya yazma ve okuma işlemleri `DosyaYoneticisi` sınıfına ayrıldı.
- **Açık/Kapalı Prensibi (OCP):** Mevcut sınıfları değiştirmeden yeni cihaz türleri eklenebilir yapı kuruldu.

## Programın Nasıl Çalıştırılacağı
1. Bilgisayarınızda .NET SDK yüklü olduğundan emin olun.
2. Proje klasöründe terminali açın ve şu komutu çalıştırın:
   ```bash
   dotnet run
