# AI-POWERED BUSINESS REPORTING PIPELINE
## Proje Tanımı, Teknik Tasarım ve Geliştirme Yol Haritası

**Proje Türü:** Yapay Zekâ Destekli İş Analizi ve Raporlama Otomasyonu  
**Proje Versiyonu:** v1.0 (MVP)  
**Geliştirme Dili:** Python  
**Tahmini Geliştirme Süresi:** 7-10 gün (MVP), 3-4 hafta esnek takvim  
**Hedef Kullanım Alanları:** Data Analytics, Business Intelligence, Machine Learning, Generative AI ve Automation

---

# 1. PROJE ÖZETİ

AI-Powered Business Reporting Pipeline, işletmelerin satış ve stok verilerini otomatik olarak analiz eden, performans göstergelerini hesaplayan, olağandışı değişimleri tespit eden ve yapay zekâ destekli iş içgörüleri oluşturan bir raporlama sistemidir.

Proje kapsamında Python tabanlı veri işleme ve analiz altyapısı, istatistiksel anomali tespit yöntemleri, Large Language Model (LLM) API entegrasyonu ve otomasyon mekanizmaları bir araya getirilecektir.

Sistem, öncelikle yapılandırılmış iş verilerini analiz ederek temel performans göstergelerini (KPI) hesaplayacak ve zaman içerisindeki değişimleri inceleyecektir. Z-Score ve hareketli ortalama yöntemleri kullanılarak satış ve stok göstergelerindeki olağandışı durumlar belirlenecektir.

Analiz sonuçları, LLM API aracılığıyla doğal dilde yorumlanacak ve yöneticilere yönelik özetler, önemli bulgular ve öneriler oluşturulacaktır.

Yapay zekâ tarafından üretilen çıktılar, yapılandırılmış JSON formatında alınacak ve Python tabanlı doğrulama mekanizmasından geçirilecektir. Doğrulanan sonuçlar HTML raporuna dönüştürülerek e-posta yoluyla otomatik olarak iletilecektir.

Sistemin belirli aralıklarla GitHub Actions üzerinden otomatik çalıştırılması sağlanacaktır.

Projenin temel yaklaşımı, LLM'i tek başına bir analiz aracı olarak kullanmak yerine, deterministik veri analizi ve doğrulama mekanizmalarıyla desteklenen bir iş raporlama sistemine entegre etmektir.

# 2. PROJENİN AMACI

İşletmelerde haftalık performans analizi ve raporlama süreçleri çoğunlukla manuel işlemler gerektirmektedir. Farklı kaynaklardan alınan verilerin birleştirilmesi, KPI hesaplamalarının yapılması, olağandışı değişimlerin belirlenmesi ve sonuçların yöneticilere sunulması zaman alıcı süreçlerdir.

Bu proje, söz konusu süreçleri otomatikleştirerek veriden karar desteğine uzanan bir raporlama altyapısı oluşturmayı amaçlamaktadır.

Temel hedefler:

1. **Veri analizi:** Satış ve stok verilerini otomatik işlemek ve temel performans göstergelerini hesaplamak.
2. **Anomali tespiti:** İstatistiksel yöntemlerle olağandışı satış ve stok hareketlerini belirlemek.
3. **Yapay zekâ destekli yorumlama:** LLM kullanarak analitik sonuçları doğal dilde açıklamak ve iş önerileri oluşturmak.
4. **Çıktı doğrulama:** LLM tarafından oluşturulan yorumların ve sayısal ifadelerin doğruluğunu kontrol etmek.
5. **Raporlama:** Analiz sonuçlarını düzenli ve anlaşılır HTML raporlarına dönüştürmek.
6. **Otomasyon:** Raporların belirlenen zamanlarda otomatik oluşturulmasını ve e-posta yoluyla iletilmesini sağlamak.
7. **Kalite kontrol:** Analiz, anomali tespiti ve yapay zekâ çıktılarının test edilebilir olmasını sağlamak.

# 3. PROJENİN KULLANIM SENARYOSU

Proje, örnek bir e-ticaret şirketinin satış ve stok süreçleri temel alınarak geliştirilecektir.

Şirketin farklı ürün kategorilerinde satış yaptığı, çeşitli bölgelerde faaliyet gösterdiği ve dönemsel kampanyalar düzenlediği varsayılacaktır.

Şirket yöneticisi her hafta satış performansını değerlendirmek ve dikkat edilmesi gereken durumları öğrenmek istemektedir.

Sistem aşağıdaki süreci gerçekleştirecektir:

1. Satış, ürün, stok ve kampanya verileri sisteme alınır.
2. Python veri işleme modülü verileri temizler ve analiz için hazırlar.
3. KPI hesaplama modülü toplam gelir, satış miktarı, büyüme oranı ve stok göstergelerini hesaplar.
4. Anomali tespit modülü olağandışı satış ve stok hareketlerini belirler.
5. Python analiz sonuçlarını ve ilgili kampanya bilgilerini LLM'e gönderir.
6. LLM, analiz sonuçlarını yorumlayarak yapılandırılmış JSON çıktısı oluşturur.
7. Doğrulama modülü LLM çıktısını kontrol eder.
8. Onaylanan sonuçlar HTML raporuna dönüştürülür.
9. Rapor belirlenen e-posta adresine gönderilir.

Örnek yönetici soruları ve rapor içerikleri:

- Geçen haftaya göre satış performansı nasıl değişti?
- En fazla satış düşüşü hangi ürün kategorisinde gerçekleşti?
- Hangi bölgelerde olağandışı satış hareketleri gözlemlendi?
- Kritik stok seviyesine ulaşan ürünler hangileri?
- Kampanya dönemlerinde satış performansı nasıl değişti?
- İşletmenin dikkat etmesi gereken temel riskler nelerdir?

İlk sürümde sistem interaktif bir chatbot olmayacak; belirlenen raporlama dönemine göre çalışan otomatik bir pipeline olacaktır.

# 4. PROJENİN KAPSAMI VE MODÜLLERİ

## 4.1. Sentetik Veri Üretimi

Projenin ilk aşamasında gerçek bir şirkete ait veri kullanılmayacağından, gerçek iş süreçlerini taklit eden sentetik bir e-ticaret veri seti oluşturulacaktır.

Veri seti rastgele ve birbirinden bağımsız gözlemlerden oluşmayacak; belirli zaman eğilimleri, kampanya etkileri ve bilinçli olarak oluşturulmuş anomali senaryoları içerecektir.

### Oluşturulacak veri tabloları

| Tablo | İçerik |
|---|---|
| Sales | Satış tarihi, ürün, miktar, fiyat, gelir |
| Products | Ürün kimlikleri, isimleri ve kategorileri |
| Inventory | Stok miktarları ve kritik stok seviyeleri |
| Regions | Bölge ve şehir bilgileri |
| Campaigns | Kampanya tarihleri, indirim oranları ve kapsamları |

### Oluşturulacak özel senaryolar

- Bir ürün kategorisinde ani satış düşüşü.
- Bir bölgede kampanya nedeniyle satış artışı.
- Belirli ürünlerde stok seviyesinin kritik düzeye inmesi.
- İade oranında beklenmedik yükseliş.
- Haftalık satışlarda düzenli düşüş eğilimi.
- Dönemsel ve mevsimsel satış değişimleri.

### Ground-truth anomaly labels

Veri üretimi sırasında bilinçli olarak oluşturulan anomaliler ayrıca etiketlenecektir.

`anomaly_labels.csv` dosyasında aşağıdaki alanlar bulunacaktır:

- Date
- Product_ID veya Category
- Region
- Anomaly_Type
- Expected_Anomaly
- Scenario_ID

Bu etiketler, anomali tespit yöntemlerinin performansını değerlendirmek amacıyla kullanılacaktır.

Sentetik veri üreticisi ile anomali etiketleri aynı senaryo tanımlarından üretilecek ve etiketler anomali tespit modellerinin girdilerine dahil edilmeyecektir.

### Veri kaynakları

İlk sürümde CSV dosyaları kullanılacaktır. İhtiyaç halinde Parquet formatı da değerlendirilebilir.

SQLite veya harici veritabanı kullanımı MVP kapsamında zorunlu değildir.

## 4.2. Veri İşleme ve KPI Hesaplama Modülü

Bu modül, farklı kaynaklardan gelen verileri analiz edilebilir hale getirmekten sorumludur.

Gerçekleştirilecek işlemler:

- Eksik ve hatalı verilerin kontrol edilmesi.
- Yinelenen kayıtların belirlenmesi.
- Veri tiplerinin düzenlenmesi.
- Tabloların birleştirilmesi.
- Tarih ve kategorik değişkenlerin düzenlenmesi.
- Gerekli yeni değişkenlerin oluşturulması.
- KPI hesaplamalarının gerçekleştirilmesi.

### Hesaplanacak temel KPI'lar

| KPI | Açıklama |
|---|---|
| Total Revenue | Toplam satış geliri |
| Total Units Sold | Satılan toplam ürün miktarı |
| Average Order Value | Ortalama sipariş tutarı |
| Revenue Growth | Gelir büyüme oranı |
| Sales Growth | Satış miktarındaki değişim |
| Return Rate | İade oranı |
| Inventory Level | Mevcut stok miktarı |
| Inventory Turnover | Stok devir hızı |
| Category Performance | Kategori bazında performans |
| Regional Performance | Bölgesel satış performansı |

KPI hesaplamaları Python üzerinden deterministik olarak gerçekleştirilecektir. LLM'e doğrudan ham tablolar gönderilmesi yerine hesaplanmış ve özetlenmiş sonuçlar iletilecektir.

Analiz sonuçları sonraki modüllerde kullanılmak üzere JSON formatında saklanacaktır.

Raporlama dönemi, komut satırından verilen `--as-of` parametresiyle belirlenecektir.

Örnek:

`python main.py --as-of 2026-01-12`

Bu parametre, raporun hangi tarih itibarıyla oluşturulacağını belirleyecek ve son tamamlanmış raporlama haftası hesaplanacaktır.

Böylece sabit sentetik veri seti üzerinde farklı raporlama dönemleri test edilebilecektir.

**Kullanılacak teknolojiler:**
- Python
- Pandas
- NumPy
- JSON

## 4.3. Anomali Tespit Modülü

Bu modül, işletmenin normal çalışma düzeninden önemli ölçüde farklılaşan durumları belirleyecektir.

İlk sürümde iki temel yöntem kullanılacaktır.

### A. Z-Score

Bir gözlemin ortalamadan kaç standart sapma uzaklıkta olduğunu ölçerek olağandışı değerleri belirler.

Satış miktarı, gelir ve iade oranı gibi değişkenlerde kullanılabilir.

Z-Score hesaplamasında ilgili ürün veya kategori için geçmiş dönem verileri kullanılacak; gelecekteki gözlemlerin geçmiş dönem hesaplamalarına sızması önlenecektir.

### B. Moving Average (Hareketli Ortalama)

Son 7 günlük veya 14 günlük ortalama değerler hesaplanarak mevcut satış performansının geçmiş dönemlerle karşılaştırılması sağlanacaktır.

Örneğin günlük satışların son 7 günlük ortalamasından belirgin biçimde düşük olması bir uyarı oluşturabilir.

### Anomali değerlendirmesi

Sentetik veri üretiminde bilerek oluşturulan anomaliler, `anomaly_labels.csv` dosyasında saklanacaktır.

Tespit sonuçları bu etiketlerle karşılaştırılarak aşağıdaki metrikler hesaplanacaktır:

- Precision
- Recall
- F1-score

Bu değerlendirme, sentetik veride bilinen ve önceden enjekte edilmiş anomaliler üzerinden gerçekleştirilecektir.

Dolayısıyla elde edilen performans sonuçları gerçek işletme verilerindeki genel model başarısı olarak yorumlanmayacaktır.

Isolation Forest, ilk sürümün zorunlu parçası değildir. İlerleyen sürümlerde karşılaştırma amacıyla eklenebilir.

**Kullanılacak teknolojiler:**
- Python
- Pandas
- NumPy
- Scikit-learn (gerektiğinde metrikler için)
- Matplotlib

## 4.4. LLM API Entegrasyonu ve AI Analysis Modülü

Bu modül, projenin yapay zekâ katmanını oluşturacaktır.

Python ve anomali tespit modüllerinden gelen analiz sonuçları LLM API aracılığıyla modele iletilecektir.

LLM'in temel görevleri:

- Yönetici özeti oluşturmak.
- Önemli performans değişimlerini açıklamak.
- Tespit edilen anomalileri yorumlamak.
- Kampanya ve satış değişimlerini birlikte değerlendirmek.
- Potansiyel riskleri belirlemek.
- İşletmeye yönelik öneriler oluşturmak.

### API entegrasyonu

OpenAI API veya Gemini API kullanılacaktır.

Python uygulamasından HTTP istekleri gönderilecek, analiz sonuçları modele iletilecek ve yanıtlar uygulamaya geri alınacaktır.

### Structured Output

LLM'in serbest biçimli metin üretmesi yerine belirlenen JSON şemasına uygun yanıt oluşturması sağlanacaktır.

Örnek çıktı:

{
  "executive_summary": "Haftalık satışlarda düşüş gözlemlenmiştir.",
  "findings": [
    {
      "metric_id": "sales_growth",
      "value": -15.0,
      "unit": "percent",
      "severity": "high",
      "description": "Satışlar önceki haftaya göre azalmıştır."
    }
  ],
  "recommendations": [
    {
      "action": "Düşüş gösteren kategorilerin performansı incelenmelidir.",
      "priority": "high"
    }
  ]
}

JSON yapısının doğruluğu Pydantic ile kontrol edilecektir.

LLM'e yalnızca gerekli KPI'lar, anomali sonuçları ve ilgili kampanya bilgileri gönderilecektir.

## 4.5. Validation & Quality Control Modülü

Bu modül, yapay zekâ tarafından oluşturulan raporların güvenilirliğini artırmayı amaçlamaktadır.

Özellikle sayısal iddiaların yanlış veya tutarsız biçimde raporlanmasının önüne geçilecektir.

### Sayısal doğrulama stratejisi

Öncelikli yöntem, sayısal değerleri LLM'in serbest metin içerisinde üretmesini engellemektir.

Python tarafından hesaplanan KPI değerleri, rapor şablonunda doğrudan kullanılacaktır.

LLM'in görevi bu değerleri yorumlamak ve sayısal iddialar yerine belirli KPI kimliklerine referans veren açıklamalar üretmek olacaktır.

Örneğin:

{
  "metric_id": "sales_growth",
  "statement": "Satışlarda belirgin bir düşüş gözlemlenmiştir."
}

HTML raporu oluşturulurken gerçek yüzde değeri Python tarafından ilgili KPI'dan alınacaktır.

Böylece LLM'in yanlış bir yüzde üretmesi riski azaltılacaktır.

İleride serbest metin içerisindeki sayısal ifadeler için ek regex kontrolleri de eklenebilir.

### Doğrulama mekanizmaları

1. JSON şemasının Pydantic ile doğrulanması.
2. Referans verilen KPI kimliklerinin mevcut olup olmadığının kontrolü.
3. KPI değerlerinin Python hesaplamalarıyla eşleşmesi.
4. Geçersiz veya kaynağı bulunmayan metrik referanslarının reddedilmesi.
5. Eksik veya hatalı çıktıların rapor aşamasına geçmesinin engellenmesi.

### Hata yönetimi

Doğrulama başarısız olduğunda sistem en fazla iki kez yeniden üretim denemesi gerçekleştirecektir.

İki denemeden sonra da doğrulama başarısız olursa:

- LLM tarafından üretilen yorumlar rapordan çıkarılacaktır.
- Python tarafından hesaplanan KPI ve anomali sonuçları kullanılacaktır.
- Yalnızca doğrulanmış analitik verileri içeren temel rapor gönderilecektir.
- LLM hatası log dosyasına kaydedilecektir.

Böylece yapay zekâ servisindeki hatalar bütün raporlama sürecini durdurmayacaktır.

**Kullanılacak teknolojiler:**
- Python
- Pydantic
- JSON
- Pytest

## 4.6. HTML Raporlama Modülü

Doğrulanmış analiz sonuçları HTML formatında rapora dönüştürülecektir.

PDF oluşturma ilk sürüm için zorunlu değildir.

### Rapor içeriği

1. Yönetici özeti.
2. Genel performans göstergeleri.
3. Haftalık satış değişimleri.
4. Ürün kategorisi performansı.
5. Bölgesel performans.
6. Anomali tespit sonuçları.
7. Kampanya performansı.
8. LLM tarafından oluşturulan bulgular.
9. İş önerileri.
10. Raporlama tarihi ve veri kalite bilgisi.

HTML raporu, tablo ve grafiklerle desteklenerek anlaşılır ve profesyonel bir görünüme sahip olacaktır.

**Kullanılacak teknolojiler:**
- Python
- HTML
- CSS
- Jinja2
- Matplotlib (grafik oluşturma)

## 4.7. E-posta Otomasyonu

Oluşturulan HTML raporu belirlenen e-posta adresine otomatik olarak gönderilecektir.

E-posta gönderimi için SMTP kullanılacaktır.

Gmail tercih edilmesi durumunda iki aşamalı doğrulama ve uygulama şifresi kullanılacaktır.

Gizli bilgiler `.env` dosyasında tutulacak, GitHub ortamında ise Secrets aracılığıyla sağlanacaktır.

**Kullanılacak teknolojiler:**
- Python smtplib
- email.mime
- Gmail SMTP
- Environment Variables

## 4.8. GitHub Actions Otomasyonu

Projenin belirli zamanlarda otomatik çalıştırılması için GitHub Actions kullanılacaktır.

Haftalık workflow aşağıdaki işlemleri gerçekleştirecektir:

1. Python ortamının hazırlanması.
2. Bağımlılıkların yüklenmesi.
3. Sentetik veya güncel verilerin hazırlanması.
4. Veri analizinin çalıştırılması.
5. Anomali tespitinin gerçekleştirilmesi.
6. LLM API çağrısının yapılması.
7. Çıktıların doğrulanması.
8. HTML raporunun oluşturulması.
9. E-posta gönderimi.

Workflow, GitHub Secrets üzerinden API anahtarı ve e-posta bilgilerine erişecektir.

Raporlama tarihi workflow içerisinde parametre olarak yönetilebilecek ve manuel tetikleme ile farklı tarihlerde test yapılabilecektir.

GitHub Actions zamanlanmış görevlerinin yoğunluk nedeniyle gecikebileceği ve herkese açık depolarda 60 gün boyunca depo aktivitesi olmazsa schedule workflow'un otomatik olarak devre dışı kalabileceği dokümantasyonda belirtilecektir.

**Kullanılacak teknolojiler:**
- GitHub Actions
- YAML
- GitHub Secrets
- Python

# 5. KULLANILACAK TEKNOLOJİLER

| Kategori | Teknoloji | Kullanım amacı |
|---|---|---|
| Programlama | Python | Ana geliştirme dili |
| Veri analizi | Pandas | Veri işleme ve KPI analizi |
| Sayısal işlemler | NumPy | Matematiksel hesaplamalar |
| Makine öğrenmesi | Scikit-learn | Anomali değerlendirme metrikleri |
| LLM | OpenAI API veya Gemini API | AI yorumlama |
| API | REST API, HTTP | Model bağlantısı |
| Veri formatı | JSON | Modüller arası veri alışverişi |
| Doğrulama | Pydantic | Yapılandırılmış çıktı kontrolü |
| Görselleştirme | Matplotlib | Grafik üretimi |
| Raporlama | HTML, CSS, Jinja2 | Rapor oluşturma |
| Otomasyon | GitHub Actions | Zamanlanmış çalışma |
| E-posta | SMTP | Otomatik rapor gönderimi |
| Test | Pytest | Fonksiyon ve entegrasyon testleri |
| Versiyon kontrolü | Git, GitHub | Kod yönetimi |

MVP'de RAG, LangChain, LangGraph, PyTorch, LSTM, Autoencoder, Streamlit ve SQLite kullanılmayacaktır.

# 6. SİSTEM MİMARİSİ VE VERİ AKIŞI

Sistem sabit bir iş akışı üzerinden çalışacaktır.

1. Data Sources: CSV dosyalarından veriler alınır.
2. Data Processing: Veriler temizlenir ve analiz için hazırlanır.
3. KPI Calculation: Performans göstergeleri hesaplanır.
4. Anomaly Detection: İstatistiksel yöntemlerle anomaliler belirlenir.
5. LLM Analysis: Analiz sonuçları API aracılığıyla LLM'e gönderilir.
6. Validation: LLM çıktıları doğrulanır.
7. Reporting: HTML raporu oluşturulur.
8. Automation: Rapor e-posta yoluyla gönderilir.

Her modül bağımsız olarak test edilebilir ve hata durumları loglanabilir olacaktır.

# 7. PROJE KLASÖR YAPISI

AI-Business-Reporting-Pipeline/

- data/
  - raw/
  - processed/
  - anomaly_labels.csv
- src/
  - data_generator.py
  - data_processing.py
  - kpi_calculation.py
  - anomaly_detection.py
  - llm_engine.py
  - validation.py
  - report_generator.py
  - email_service.py
- templates/
  - weekly_report.html
- tests/
  - test_data.py
  - test_kpis.py
  - test_anomalies.py
  - test_validation.py
- reports/
  - sample_report.html
- logs/
- .github/
  - workflows/
    - weekly_report.yml
- main.py
- requirements.txt
- .env.example
- .gitignore
- README.md

# 8. GELİŞTİRME PLANI

MVP geliştirme süreci yedi temel adımdan oluşacaktır.

| Adım | Yapılacak işler |
|---|---|
| 1 | Sentetik veri üretimi ve ground-truth etiketleri |
| 2 | KPI hesaplama ve birim testleri |
| 3 | Z-Score ve hareketli ortalama ile anomali tespiti |
| 4 | LLM API ve Pydantic Structured Output |
| 5 | Validation modülü |
| 6 | HTML raporlama ve e-posta otomasyonu |
| 7 | GitHub Actions, README ve örnek rapor |

Hedef geliştirme süresi 7-10 gün olmakla birlikte, öğrenme, hata ayıklama ve entegrasyon aşamaları dikkate alınarak 3-4 haftalık esnek bir takvim ayrılması önerilmektedir.

# 9. TEST VE BAŞARI KRİTERLERİ

Projenin başarısı yalnızca bütün modüllerin çalışmasıyla değil, doğru sonuçlar üretmesiyle değerlendirilecektir.

### Veri üretimi
- Tabloların tutarlı oluşturulması.
- Ground-truth etiketlerinin doğru senaryolarla eşleşmesi.
- Farklı raporlama tarihlerinin desteklenmesi.

### KPI hesaplama
- Gelir ve satış miktarı hesaplamalarının doğruluğu.
- Büyüme oranlarının doğru hesaplanması.
- Kategori ve bölge bazlı sonuçların doğrulanması.

### Anomali tespiti
- Bilinen sentetik anomalilerin tespit edilmesi.
- Precision, Recall ve F1-score hesaplanması.
- Z-Score ve hareketli ortalama yöntemlerinin karşılaştırılması.

### LLM ve doğrulama
- Geçerli JSON çıktısı oluşturulması.
- Geçersiz KPI referanslarının yakalanması.
- Hatalı çıktılarda yeniden deneme mekanizmasının çalışması.
- LLM başarısız olduğunda temel raporun oluşturulabilmesi.

### Otomasyon
- HTML raporunun doğru oluşturulması.
- E-posta gönderiminin başarılı olması.
- GitHub Actions workflow'unun çalışması.
- API anahtarlarının güvenli saklanması.

Sentetik anomaliler üzerinde elde edilen performans değerleri README'de açıkça sentetik veri ve bilinen enjekte edilmiş anomalilerle yapılan değerlendirme olarak tanımlanacaktır.

# 10. GÜVENLİK VE MALİYET YÖNETİMİ

- API anahtarları `.env` dosyasında tutulacaktır.
- `.env` dosyası GitHub'a yüklenmeyecektir.
- GitHub Actions ortamında Secrets kullanılacaktır.
- Gerçek müşteri bilgileri içermeyen sentetik veriler kullanılacaktır.
- LLM'e yalnızca gerekli KPI ve analiz sonuçları gönderilecektir.
- API kullanım maliyetleri takip edilecektir.
- LLM çıktısı doğrulanmadan rapora dahil edilmeyecektir.
- LLM servisi başarısız olduğunda temel raporlama süreci çalışmaya devam edecektir.

# 11. CV VE KARİYER AÇISINDAN KAZANIMLAR

Proje, mevcut veri analizi ve makine öğrenmesi deneyimini LLM tabanlı uygulamalar ve otomasyon teknolojileriyle birleştirmeyi amaçlamaktadır.

Geliştirme sürecinde kazanılması hedeflenen yetkinlikler:

**Data Analytics & Business Intelligence**
- Veri işleme ve KPI analizi.
- İş performansı değerlendirme.
- Anomali analizi ve raporlama.

**Machine Learning**
- İstatistiksel anomali tespiti.
- Ground-truth oluşturma.
- Model değerlendirme metrikleri.

**Artificial Intelligence**
- LLM API entegrasyonu.
- Prompt engineering.
- Structured Output.
- Pydantic ile çıktı doğrulama.

**Software Development & Automation**
- REST API kullanımı.
- Modüler Python geliştirme.
- GitHub Actions.
- SMTP ve otomatik raporlama.
- Pytest ile test geliştirme.

# 12. PROJE SONUNDA ELDE EDİLECEK ÇIKTILAR

1. Sentetik e-ticaret veri seti.
2. Ground-truth anomali etiketleri.
3. Veri işleme ve KPI hesaplama modülleri.
4. Z-Score ve hareketli ortalama tabanlı anomali tespit sistemi.
5. LLM API entegrasyonu.
6. Pydantic tabanlı yapılandırılmış çıktı mekanizması.
7. Sayısal iddia ve KPI referans doğrulama sistemi.
8. Otomatik HTML rapor oluşturma.
9. E-posta gönderim mekanizması.
10. GitHub Actions workflow.
11. Pytest test dosyaları.
12. README ve örnek rapor.

# 13. GELECEK SÜRÜMLER VE GENİŞLETME PLANI

MVP tamamlandıktan sonra sistem aşağıdaki özelliklerle genişletilebilir.

### v1.1 – Advanced Anomaly Detection
- Isolation Forest.
- Çok değişkenli anomali tespiti.
- Farklı anomali yöntemlerinin karşılaştırılması.

### v1.2 – RAG Integration
- Şirket politika dokümanlarının sisteme eklenmesi.
- PDF metin çıkarımı.
- Embedding oluşturma.
- FAISS veya ChromaDB ile vektör arama.
- Kaynak gösterimli AI yorumları.

### v1.3 – Interactive BI Interface
- Streamlit arayüzü.
- Grafik ve KPI panelleri.
- Doğal dilde soru-cevap.
- Kullanıcı kontrollü rapor oluşturma.

### v1.4 – Advanced Forecasting
- LightGBM veya XGBoost ile satış tahmini.
- Gelişmiş özellik mühendisliği.
- Zaman serisi model değerlendirmesi.

# 14. SONUÇ

AI-Powered Business Reporting Pipeline, geleneksel veri analizi ve raporlama süreçlerini LLM ve otomasyon teknolojileriyle birleştiren modüler bir iş zekâsı sistemidir.

Projenin temel farkı, LLM'in yalnızca metin üretmesini değil, Python tarafından hesaplanan ve test edilen analitik sonuçları yorumlamasını sağlamaktır.

İstatistiksel anomali tespiti, yapılandırılmış yapay zekâ çıktıları ve doğrulama mekanizması sistemin güvenilirliğini artıran temel bileşenlerdir.

Proje, küçük ve tamamlanabilir bir MVP olarak geliştirilecek; daha ileri seviye teknolojiler sonraki sürümlere bırakılacaktır.

**Nihai hedef:** Veri alımından analize, anomali tespitinden LLM destekli yorumlamaya ve otomatik raporlamaya kadar uzanan, test edilmiş ve GitHub üzerinde sergilenebilir bir Business Reporting Pipeline geliştirmektir.


Günlük çalışma programı
15 iş günü
 Günde 3–4 saat

1. Hafta – Veri altyapısı ve analitik


1. Gün – Proje kurulumu ve veri mimarisi

Öğrenilecekler: Git, GitHub, Python sanal ortamı, proje klasör yapısı, ilişkisel veri modeli.

Yapılacaklar:
- GitHub reposu oluştur: AI-Business-Reporting-Pipeline
- Python sanal ortamını kur.
- requirements.txt ve .gitignore oluştur.
- Proje klasörlerini hazırla.
- Beş tablonun kolonlarını ve ilişkilerini kesinleştir.
- Veri sözlüğü (data_dictionary.md) oluştur.
Gün sonu çıktısı
 Çalışan proje iskeleti, veri sözlüğü ve GitHub reposu.





2. Gün – Sentetik satış ve ürün verileri

Öğrenilecekler: Pandas, NumPy, rastgele veri üretimi, CSV, veri tipleri.

Yapılacaklar:
- Products.csv oluştur.
- Regions.csv oluştur.
- Sales.csv üreticisini yaz.
- Her satış satırının bir sipariş kalemi olduğunu belirle.
- Aynı order_id değerinin birden fazla satırda bulunabilmesini sağla.
- Satış tarihlerini ve ürün/bölge ilişkilerini kontrol et.
Gün sonu çıktısı
 Ürün, bölge ve satış CSV dosyaları.







3. Gün – Stok, kampanya ve anomali senaryoları

Öğrenilecekler: Zaman serisi veri yapısı, veri ilişkileri, kontrollü sentetik veri üretimi.

Yapılacaklar:
- Tarihli stok snapshot verilerini üret.
- Campaigns.csv oluştur.
- Normal satış ve stok davranışlarını tanımla.
- Satış düşüşü, ani artış ve iade artışı senaryoları ekle.
- Trend ve kritik stok senaryolarını oluştur.
- anomaly_labels.csv üret.
- Rastgelelik için sabit seed kullan.
Gün sonu çıktısı
 Beş ana veri tablosu ve anomali etiketleri.





4. Gün – Veri temizleme ve doğrulama

Öğrenilecekler: Pandas veri temizleme, null değerler, duplicate kayıtlar, veri doğrulama.

Yapılacaklar:
- Eksik değer kontrolleri yap.
- Tekrarlanan kayıtları kontrol et.
- Tarih ve sayısal kolonların tiplerini doğrula.
- product_id, region_id ilişkilerini kontrol et.
- İade miktarının satış miktarını aşmadığını doğrula.
- Geçersiz kayıtlar için hata yönetimi oluştur.
Gün sonu çıktısı
 Veri doğrulama ve temizleme modülü.




5. Gün – KPI hesaplama modülü

Öğrenilecekler: İş metrikleri, Pandas groupby, merge, aggregation, dönem karşılaştırması.

Yapılacaklar:
- Total Revenue
- Units Sold
- Average Order Value
- Revenue Growth
- Sales Growth
- Return Rate
- Inventory Level
- Inventory Turnover
KPI'ları günlük, haftalık, kategori ve bölge bazında hesapla.

Gün sonu çıktısı
 kpi_calculation.py ve örnek KPI çıktısı.



Hafta sonu kontrolü: Veri setini baştan sona üretip yükleyebilmeli, temizleyebilmeli ve KPI hesaplayabilmelisin. Henüz LLM veya e-posta entegrasyonuna geçme.
2. Hafta – Anomali tespiti ve LLM entegrasyonu


6. Gün – İstatistiksel anomali tespiti

Öğrenilecekler: Z-score, standart sapma, hareketli ortalama, zaman serisi analizi.

Yapılacaklar:
- Z-score hesaplama fonksiyonunu yaz.
- 7 ve 14 günlük hareketli ortalama oluştur.
- Haftanın günü etkisini kontrol et.
- Kategori ve bölge bazında anomali ara.
- Tespit edilen anomalileri ayrı CSV dosyasına kaydet.
Gün sonu çıktısı
 anomaly_detection.py ilk sürümü.






7. Gün – Trend ve iş kuralı uyarıları

Öğrenilecekler: İş kuralları, trend analizi, eşik tabanlı kontrol.

Yapılacaklar:
- Dört hafta üst üste düşüş kontrolü.
- Kritik stok eşiği kontrolü.
- İstatistiksel anomali ile iş uyarılarını ayır.
- Anomali türlerini etiketle.
- Tarih, kategori, bölge ve tür bazında eşleştirme yap.
Gün sonu çıktısı
 Üç farklı uyarı türünü destekleyen sistem.








8. Gün – Anomali değerlendirme ve test

Öğrenilecekler: Precision, Recall, F1-score, confusion matrix, pytest.

Yapılacaklar:
- Gerçek etiketlerle tespitleri eşleştir.
- ±1 günlük toleransı uygula.
- Precision, Recall ve F1 hesapla.
- Yanlış pozitifleri ve kaçırılan anomalileri incele.
- Sentetik verideki sonuçların sınırlamalarını belgele.
Gün sonu çıktısı
 Anomali performans raporu ve temel testler.







9. Gün – LLM API entegrasyonu

Öğrenilecekler: LLM, API, REST, HTTP, JSON, prompt engineering, API key güvenliği.

Yapılacaklar:
- OpenAI veya Gemini API tercihini yap.
- API anahtarını .env dosyasında sakla.
- KPI ve anomali özetlerini LLM'e gönder.
- Yapılandırılmış JSON yanıtı iste.
- metric_id, severity, statement alanlarını al.
- LLM'in ham satış tablolarını görmesini engelle.
Gün sonu çıktısı
 Çalışan llm_engine.py.




10. Gün – LLM çıktısının doğrulanması

Öğrenilecekler: Pydantic, regex, exception handling, retry mekanizması.

Yapılacaklar:
- Pydantic modellerini tanımla.
- Geçersiz metric_id kontrolü yap.
- Severity değerlerini sınırla.
- Metinlerde rakam kontrolü uygula.
- Bozuk JSON yanıtlarını yakala.
- En fazla iki yeniden deneme uygula.
- Başarısızlık durumunda LLM yorumlarını atlayıp rapor üret.
Gün sonu çıktısı
 Güvenilir LLM doğrulama modülü.



Hafta sonu kontrolü: Sistem KPI hesaplayabilmeli, anomali tespit edebilmeli ve LLM'den doğrulanmış yorum alabilmeli. LLM başarısız olduğunda da sistem çalışmaya devam etmeli.
3. Hafta – Raporlama, otomasyon ve yayınlama

11. Gün – HTML rapor tasarımı

Öğrenilecekler: HTML, CSS, Jinja2, Matplotlib grafik oluşturma.

Yapılacaklar:
- Yönetici özeti alanı oluştur.
- KPI kartlarını tasarla.
- Önceki dönemle karşılaştırmaları ekle.
- Kategori ve bölge performanslarını göster.
- Anomali ve iş uyarılarını listele.
- LLM yorumlarını ilgili KPI'larla eşleştir.
- Grafik ve tabloları rapora yerleştir.
Gün sonu çıktısı
 Profesyonel HTML haftalık rapor.






12. Gün – E-posta servisi

Öğrenilecekler: SMTP, e-posta otomasyonu, environment variables.

Yapılacaklar:
- E-posta gönderme fonksiyonunu oluştur.
- HTML raporunu e-posta içeriğine ekle.
- Gmail uygulama şifresini güvenli şekilde kullan.
- Gönderim hatalarını yakala.
- --no-email seçeneğini ekle.
Gün sonu çıktısı
 Manuel çalıştırılabilen e-posta sistemi.






13. Gün – Ana uygulama ve modüllerin birleştirilmesi

Öğrenilecekler: Python modüler programlama, argparse, logging, pipeline orchestration.

Yapılacaklar:
- main.py dosyasını oluştur.
- Tüm modülleri sırayla çalıştır.
- --as-of parametresini ekle.
- --no-email parametresini ekle.
- Loglama sistemini oluştur.
- Hata durumlarında kontrollü kapanma sağla.
Gün sonu çıktısı
 Tek komutla çalışan uygulama.





14. Gün – Testler ve GitHub Actions

Öğrenilecekler: GitHub Actions, YAML, CI/CD, GitHub Secrets, mock testing.

Yapılacaklar:
- KPI testlerini tamamla.
- Anomali testlerini tamamla.
- LLM için sahte yanıtlar kullan.
- Bozuk JSON, rakam içeren metin ve geçersiz ID senaryolarını test et.
- GitHub Actions workflow dosyasını oluştur.
- API anahtarlarını GitHub Secrets üzerinden aktar.
- Haftalık sabit demo tarihli otomasyonu ayarla.
Gün sonu çıktısı
 Otomatik test ve zamanlanmış workflow.



15. Gün – Final kontrolü ve GitHub portföyü

Öğrenilecekler: Teknik dokümantasyon, proje sunumu, yazılım kalite kontrolü.

Yapılacaklar:
- Baştan sona demo çalıştır.
- Hata ve eksikleri düzelt.
- README hazırla.
- Mimari diyagram ekle.
- Örnek HTML raporunu paylaş.
- Kullanılan teknolojileri ve kurulum adımlarını açıkla.
- Projenin sınırlarını ve sentetik veri kısıtını belirt.
Gün sonu çıktısı
 Başvuru ve mülakatlarda gösterebileceğin tamamlanmış GitHub projesi.