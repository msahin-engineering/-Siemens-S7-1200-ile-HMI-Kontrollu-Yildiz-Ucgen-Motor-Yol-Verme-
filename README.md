
# Siemens S7-1200 ile HMI Kontrollü Yıldız-Üçgen Motor Yol Verme Otomasyonu

## 📌 Proje Hakkında

Bu projede Siemens S7-1200 PLC kullanılarak üç fazlı asenkron motorun yıldız-üçgen yol verme işlemi gerçekleştirilmiştir.

PLC programı TIA Portal ortamında LAD (Merdiven Diyagramı) programlama dili kullanılarak hazırlanmıştır.

WinCC HMI arayüzü üzerinden motorun başlatılması, durdurulması, yıldız çalışma süresinin ayarlanması ve motorun çalışma durumunun izlenmesi sağlanmıştır.

Sistem, PLCSIM ve WinCC RT Simulator kullanılarak simülasyon ortamında test edilmiştir.

## 🛠️ Kullanılan Yazılımlar ve Teknolojiler

- Siemens S7-1200 PLC (CPU 1214C DC/DC/DC)
- Siemens TIA Portal V18
- LAD (Merdiven Diyagramı)
- Siemens WinCC HMI
- Siemens PLCSIM
- WinCC RT Simulator
- TON zamanlayıcı
- PLC-HMI haberleşmesi

## ⚙️ Sistemin Çalışma Prensibi

### 1. Motorun Başlatılması

- HMI ekranındaki "MOTOR START" butonuna basılır.
- PLC tarafından ana kontaktör kontrol edilir.
- Motor ilk olarak yıldız bağlantıda çalışmaya başlar.
- Yıldız çalışma süresi HMI üzerinden belirlenir.

### 2. Yıldız Bağlantıda Çalışma

- Ana kontaktör ve yıldız kontaktörü aktif olur.
- Motor yıldız bağlantıda çalışır.
- TON zamanlayıcı belirlenen süreyi sayar.
- HMI ekranında "MOTOR YILDIZ BAĞLANTIDA ÇALIŞIYOR" bilgisi görüntülenir.
- Motor görseli yeşil renkte gösterilir.

### 3. Üçgen Bağlantıya Geçiş

- Ayarlanan yıldız çalışma süresi tamamlanır.
- Yıldız kontaktörü devreden çıkar.
- Üçgen kontaktörü devreye girer.
- Motor üçgen bağlantıda çalışmaya devam eder.
- HMI ekranında "MOTOR ÜÇGEN BAĞLANTIDA ÇALIŞIYOR" bilgisi görüntülenir.
- Motor görseli mavi renkte gösterilir.

### 4. Motorun Durdurulması

- HMI ekranındaki "MOTOR STOP" butonuna basılır.
- PLC tarafından motorun çalışma komutu sonlandırılır.
- Kontaktör çıkışları pasif duruma getirilir.
- HMI ekranında "MOTOR DURUYOR" bilgisi görüntülenir.
- Motor görseli kırmızı renkte gösterilir.

## ⏱️ Yıldız Çalışma Süresinin Ayarlanması

Motorun yıldız bağlantıda çalışma süresi HMI üzerinden değiştirilebilmektedir.

PLC programında zaman kontrolü için TON zamanlayıcı kullanılmıştır.

HMI üzerinden girilen süre PLC tarafından işlenerek zamanlayıcının çalışma süresine dönüştürülmektedir.

Örnek: Yıldız çalışma süresi 10 saniye olarak ayarlandığında motor, yıldız bağlantıda belirlenen süre boyunca çalışır ve ardından üçgen bağlantıya geçer.

## 🔌 PLC Giriş ve Çıkışları

Projede kullanılan temel PLC adresleri:

| Adres | Açıklama |
|-------|----------|
| %M10.0 | HMI Motor Start |
| %M10.1 | HMI Motor Stop |
| %MW20 | Yıldız çalışma süresi |
| %Q0.0 | Ana kontaktör |
| %Q0.1 | Yıldız kontaktörü |
| %Q0.2 | Üçgen kontaktörü |
| %MW30 | Motor çalışma durumu |
| %MW40 | Grafiksel motor durumu |

## 🖥️ HMI Tasarımı

WinCC HMI arayüzünde aşağıdaki özellikler bulunmaktadır:

- Motor başlatma butonu
- Motor durdurma butonu
- Yıldız çalışma süresi ayarı
- Motorun çalışma durumunu gösteren metin alanı
- Motorun durumuna göre renk değiştiren grafiksel gösterge
- Tarih ve saat göstergesi

## 🔒 Kontaktör Kontrolü

PLC programında yıldız ve üçgen kontaktörlerinin aynı anda aktif olmasını önlemek amacıyla karşılıklı kilitleme mantığı kullanılmıştır.

- Yıldız kontaktörü aktifken üçgen kontaktörü devreye giremez.
- Üçgen kontaktörü aktifken yıldız kontaktörü devreye giremez.
- Motor durdurulduğunda kontaktör çıkışları kapatılır.

Bu kontrol mantığı, yıldız-üçgen yol verme sisteminin temel çalışma prensibine uygun olarak hazırlanmıştır.

## 📷 Proje Görselleri

### 1. Motor Durdurma Durumu

![Motor Durdurma Durumu](1.%20Motor%20Durdurma%20Durumu.png)

Motorun durdurulduğu durum ve PLC kontrol programı.

### 2. Motor Yıldız Bağlantısında Çalışma

![Motor Yıldız Bağlantısında Çalışma](2.%20Motor%20Y%C4%B1ld%C4%B1z%20Ba%C4%9Flant%C4%B1s%C4%B1nda%20%C3%87al%C4%B1%C5%9Fma.png)

Motorun yıldız bağlantıda çalışması ve HMI üzerinden durumunun izlenmesi.

### 3. Motor Üçgen Bağlantısında Çalışma

![Motor Üçgen Bağlantısında Çalışma](3.%20Motor%20%C3%9C%C3%A7gen%20Ba%C4%9Flant%C4%B1s%C4%B1nda%20%C3%87al%C4%B1%C5%9Fma.png)

Motorun yıldız bağlantıdan üçgen bağlantıya geçişi ve çalışma durumunun izlenmesi.

### 4. Motor Üçgen Bağlantısı PLC Kontrolü

![Motor Üçgen Bağlantısı PLC Kontrolü](4.%20Motor%20%C3%9C%C3%A7gen%20Ba%C4%9Flant%C4%B1s%C4%B1%20PLC%20Kontrol%C3%BC.png)

Motorun çalışma durumuna göre PLC programındaki kontrol mantığı ve HMI gösterimi.

## 📁 Proje Dosyası

Projenin TIA Portal arşiv dosyası GitHub deposunda bulunmaktadır.

**Dosya:** `MOTORA STAR-DELTA YOL VERME.zap18`

Proje dosyası TIA Portal V18 kullanılarak açılabilir.

## 🎯 Projenin Amacı

Bu projenin amacı Siemens S7-1200 PLC ile yıldız-üçgen motor yol verme sisteminin programlanmasını, zamanlayıcı kullanımını, kontaktör kontrolünü ve HMI entegrasyonunu uygulamalı olarak öğrenmektir.

Proje kapsamında aşağıdaki konularda uygulama yapılmıştır:

- PLC ile motor kontrolü
- Yıldız-üçgen yol verme mantığı
- TON zamanlayıcı kullanımı
- Kontaktörlerin karşılıklı kilitlenmesi
- HMI üzerinden motor kontrolü
- PLC ve HMI arasında veri iletişimi
- Motor çalışma durumunun grafiksel ve metinsel olarak izlenmesi

---

**Hazırlayan:** Mustafa Şahin

**Bölüm:** Elektrik-Elektronik Mühendisliği

**GitHub:** https://github.com/msahin-engineering
