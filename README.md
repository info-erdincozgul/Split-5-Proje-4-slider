# Reactstrap Carousel Uygulaması
## Proje Hakkında
Bu proje, Reactstrap kütüphanesinin Carousel bileşenini kullanarak, statik verilerden dinamik bir resim ve metin döngüsü (slayt gösterisi) oluşturan basit bir web uygulamasıdır. Projenin ana amacı, React'ta harici bir UI kütüphanesinin nasıl entegre edildiğini, bileşenlerin nasıl kullanıldığını ve state yönetiminin bu bileşenlerle nasıl çalıştığını göstermektir.

Uygulama, kampanya görsellerini ve bilgilerini kullanıcıya interaktif bir şekilde sunar. Kullanıcılar, slaytlar arasında ileri-geri oklarla veya alttaki göstergelerle geçiş yapabilir.

## Başlıca Özellikler:
* Döner Atlıkarınca (Carousel): Kampanya görselleri ve açıklamaları, kaydırılabilir bir slayt gösterisi içinde görüntülenir.
* Dinamik Veri Kullanımı: Slayt içerikleri, ayrı bir JavaScript dosyasında (sahteVeri.js) tanımlanmış bir veri dizisinden dinamik olarak oluşturulur.
* State Yönetimi: Mevcut slaytın indeksini takip etmek için React'ın useState hook'u kullanılır.
* Bileşen Tabanlı Tasarım: Uygulama; Header, Offer ve Footer gibi mantıksal bileşenlere ayrılmıştır.
## Proje Yapısı
Proje aşağıdaki temel dosyalardan oluşur:
* components/ Klasörü:
    * Footer.jsx: Sayfanın altbilgisini oluşturan bileşen.
    * Header.jsx: Sayfanın başlığını içeren bileşen.
    * Offer.jsx: Reactstrap Carousel bileşenini kullanarak döner atlıkarınca uygulamasını oluşturan ana bileşen.
* Layout.css: Sayfanın genel düzeni ve bileşen stillerini içerir.
* sahteVeri.js: Uygulamanın kullandığı sahte kampanya verilerini barındırır.
## Nasıl Çalıştırılır?
Bu projeyi yerel ortamınızda çalıştırmak için Node.js ve npm'in kurulu olması gerekmektedir. Proje, react-router-dom ve reactstrap gibi bazı harici kütüphaneleri kullanmaktadır, bu yüzden öncelikle bu paketlerin yüklenmesi gerekir.
1. Gerekli Paketleri Yükleyin: Proje klasörünüzün terminalinde aşağıdaki komutu çalıştırarak gerekli bağımlılıkları yükleyin:
```
Bash
npm install
```
2. Uygulamayı Başlatın: Bağımlılıklar yüklendikten sonra, uygulamayı geliştirme modunda başlatmak için aşağıdaki komutu kullanın:
```
Bash
npm run dev
```
3. Tarayıcıda Görüntüleyin: Komut çalıştıktan sonra, projeniz genellikle http://localhost:3000 (veya benzer bir port) adresinde otomatik olarak açılır. Açılmazsa, bu adresi tarayıcınızın adres çubuğuna elle yazarak görüntüleyebilirsiniz.