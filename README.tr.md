# Çarkıfelek - Çekiliş Uygulaması

Basit ve şık bir çarkıfelek çekiliş uygulaması. İsimleri ekleyin, çarkı çevirin ve rastgele bir kazanan seçin!

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)

## Özellikler

- **İsim Ekleme**: Tek tek veya toplu olarak isim ekleyin
- **Ağırlık Sistemi**: Her isim için 1-10 arası şans çarpanı belirleyin
- **Aynı İsim Desteği**: Aynı ismi birden fazla kez ekleyebilirsiniz (aynı renkte gösterilir)
- **Toplu Ekleme**: Virgülle veya satır satır birden fazla isim ekleyin
- **Ses Efektleri**: Çark dönerken tıklama sesi, kazanan açıklandığında kutlama melodisi
- **Animasyonlar**: 
  - Akıcı çark dönüşü
  - Ok titreme efekti (her dilim geçişinde)
  - Konfeti yağmuru (kazanan açıklandığında)
- **Responsive Tasarım**: Farklı ekran boyutlarına uyumlu

## Kullanım

1. `index.html` dosyasını tarayıcınızda açın
2. İsim girin ve "Ekle" butonuna tıklayın (veya Enter'a basın)
3. İsterseniz ağırlık değerini ayarlayın (yüksek = daha fazla şans)
4. En az 2 isim ekledikten sonra "ÇEVİR!" butonuna tıklayın
5. Çark dönsün ve kazananı görsün!

### Toplu İsim Ekleme

1. "+ Toplu İsim Ekle" butonuna tıklayın
2. İsimleri virgülle ayırarak veya her satıra bir isim yazarak girin:
   ```
   Ali, Veli, Ayşe
   ```
   veya
   ```
   Ali
   Veli
   Ayşe
   ```
3. "Hepsini Ekle" butonuna tıklayın

### Ağırlık Sistemi

Ağırlık değeri, bir ismin kazanma şansını belirler:
- Ağırlık 1: Normal şans
- Ağırlık 2: 2 kat şans
- Ağırlık 10: 10 kat şans

Örnek: Ali (ağırlık: 3) ve Veli (ağırlık: 1) varsa, Ali'nin kazanma şansı %75, Veli'nin %25'tir.

## Teknolojiler

- **HTML5 Canvas**: Çark çizimi
- **CSS3**: Animasyonlar ve stil
- **JavaScript (Vanilla)**: Uygulama mantığı
- **Web Audio API**: Ses efektleri (harici dosya gerektirmez)

## Dosya Yapısı

```
carkifelek/
└── index.html    # Tek dosyada tüm uygulama (HTML + CSS + JS)
```

## Tarayıcı Desteği

Modern tarayıcıların tümünde çalışır:
- Chrome
- Firefox
- Safari
- Edge

## Lisans

Bu proje özgürce kullanılabilir.
