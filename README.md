Message34.com Yazılım Mühendisliği Uzun Dönem Staj RaporuHazırlayan: Yazılım Mühendisliği StajyeriKurum: Message34.comDepartman: Yazılım Geliştirme ve Ar-GeKonu: Kurumsal İletişim Platformları, Dağıtık Sistemler ve Veri YönetimiDönem: 16 Hafta1. Hafta: Kurumsal Yapı, Oryantasyon ve Geliştirme Ortamının HazırlanmasıHaftanın Genel Özeti:Stajın ilk haftası, Message34.com’un kurumsal yapısını, işleyişini ve yazılım geliştirme departmanının dinamiklerini tanıma süreciyle geçti. Şirketin sunduğu temel hizmetler olan Toplu E-posta, SMS, Web Push ve İYS entegrasyonlarının teknik altyapısı hakkında genel bilgilendirme toplantılarına katıldım.Yürütülen Faaliyetler ve Süreçler:Geliştirme ortamı (Linux/Ubuntu) kuruldu. Gitflow metodolojisi öğrenildi. Master, Develop ve Feature dallarının yönetimi üzerine çalışmalar yapıldı.[Şema 1.1] Versiyon Kontrol Sistemi (Gitflow) AkışıKod snippet'igitGraph
   commit
   branch develop
   checkout develop
   commit
   branch feature/login-page
   checkout feature/login-page
   commit
   commit
   checkout develop
   merge feature/login-page
   branch release/v1.0
   checkout release/v1.0
   commit
   checkout main
   merge release/v1.0
   tag "v1.0"
2. Hafta: Veritabanı Mimarisi ve İlişkisel Veri YönetimiHaftanın Genel Özeti:Message34'ün Oracle veritabanı altyapısı incelendi. Milyonlarca satırlık veri üzerinde SQL optimizasyonu ve tablo ilişkileri (ER Diagram) üzerine çalışıldı.Yürütülen Faaliyetler ve Süreçler:Veritabanı normalizasyon kuralları incelendi. Müşteri, Kampanya ve Rapor tabloları arasındaki Foreign Key ilişkileri analiz edildi.[Şema 2.1] Varlık-İlişki (ER) DiyagramıKod snippet'ierDiagram
    MUSTERI |

|--o{ KAMPANYA : olusturur
    MUSTERI {
        int id PK
        string ad_soyad
        float kredi_bakiye
    }
    KAMPANYA |

|--|{ RAPOR : uretir
    KAMPANYA {
        int id PK
        string baslik
        datetime gonderim_zamani
    }
    RAPOR {
        int id PK
        string durum
        string hata_kodu
    }
3. Hafta: E-posta Tasarım Modülü ve Frontend TeknolojileriHaftanın Genel Özeti:Sürükle-bırak editörün çalışma mantığı ve HTML e-posta standartları incelendi. Responsive tasarımın (Mobil/Masaüstü uyumu) teknik detayları öğrenildi.Yürütülen Faaliyetler ve Süreçler:Table-based layout yapısı ve CSS inline stilleri analiz edildi.[Şema 3.1] Responsive E-posta Dönüşüm MantığıKod snippet'igraph TD
    A --> B{Ekran Genişliği}
    B -- "> 600px (Masaüstü)" --> C
    B -- "< 600px (Mobil)" --> D
    C --> E
    D --> E
4. Hafta: Backend Mimarisi ve E-posta Gönderim MotoruHaftanın Genel Özeti:Java tabanlı gönderim servisleri ve SMTP protokolü (RFC 5321) analiz edildi.Yürütülen Faaliyetler ve Süreçler:SMTP Handshake süreci ve sunucular arası komut seti incelendi.[Şema 4.1] SMTP İletişim Protokolü (Sequence Diagram)Kod snippet'isequenceDiagram
    participant Client as Message34 Sunucusu
    participant Server as Gmail/Hotmail Sunucusu
    Client->>Server: TCP Bağlantısı (Port 25)
    Server-->>Client: 220 Service Ready
    Client->>Server: EHLO message34.com
    Server-->>Client: 250 OK
    Client->>Server: MAIL FROM: <bulten@m34.com>
    Server-->>Client: 250 OK
    Client->>Server: RCPT TO: <alici@gmail.com>
    Server-->>Client: 250 OK
    Client->>Server: DATA
    Client->>Server: (E-posta İçeriği...)
    Client->>Server:. (Bitiş)
    Server-->>Client: 250 Message Accepted
    Client->>Server: QUIT
5. Hafta: E-posta Güvenliği ve Kimlik DoğrulamaHaftanın Genel Özeti:SPF, DKIM ve DMARC kayıtlarının spam filtrelerini aşmadaki rolü incelendi.[Şema 5.1] E-posta Kimlik Doğrulama AkışıKod snippet'iflowchart LR
    A[Gönderici] -->|İmzalar (Private Key)| B(E-posta)
    B -->|İletilir| C
    C -->|Sorgular| D
    D -->|SPF & Public Key| C
    C -->|Doğrular| E{Sonuç}
    E -- Geçerli --> F[Inbox]
    E -- Geçersiz --> G
6. Hafta: E-posta Doğrulama (Validation) ServisiHaftanın Genel Özeti:Hatalı ve geçersiz e-posta adreslerini temizleyen "Zero-send" doğrulama mimarisi kodlandı.[Şema 6.1] Doğrulama Hunisi (Funnel)Kod snippet'igraph TD
    A[Ham E-posta Listesi] --> B{1. Syntax Kontrolü}
    B -- Hatalı Format --> C[Geçersiz]
    B -- Uygun --> D{2. DNS/MX Kontrolü}
    D -- Domain Yok --> C
    D -- Uygun --> E{3. SMTP Kullanıcı Sorgusu}
    E -- User Unknown --> C
    E -- 250 OK --> F
7. Hafta: SMS Modülü ve SMPP ProtokolüHaftanın Genel Özeti:GSM operatörleri ile iletişim sağlayan SMPP protokolü ve SMS paket yapısı (PDU) analiz edildi.[Şema 7.1] SMS Gönderim MimarisiKod snippet'isequenceDiagram
    participant App as Message34 API
    participant Gateway as SMS Gateway
    participant Operator as Turkcell/Vodafone
    participant User as Son Kullanıcı
    App->>Gateway: Submit_SM (Mesaj Paketi)
    Gateway->>Operator: İletim İsteği
    Operator->>User: SMS Teslimi
    User-->>Operator: Teslim Raporu (DLR)
    Operator-->>Gateway: Deliver_SM (DLR)
    Gateway-->>App: Rapor İşlendi
8. Hafta: OTP Sistemleri ve API GüvenliğiHaftanın Genel Özeti:Zaman kritik OTP mesajları için öncelikli kuyruk (Priority Queue) yapısı ve Rate Limiting mekanizmaları geliştirildi.[Şema 8.1] Kuyruk Önceliklendirme YapısıKod snippet'igraph LR
    A[Gelen İstekler] --> B{Mesaj Tipi?}
    B -- OTP/Şifre --> C
    B -- Reklam/Kampanya --> D[Normal Kuyruk]
    C --> E
    D --> E
9. Hafta: İYS (İleti Yönetim Sistemi) EntegrasyonuHaftanın Genel Özeti:Devletin merkezi izin veritabanı (İYS) ile çift yönlü senkronizasyon sağlayan mimari kuruldu.[Şema 9.1] İYS Senkronizasyon DöngüsüKod snippet'isequenceDiagram
    participant M34 as Message34 DB
    participant Sync as Senkronizasyon Servisi
    participant IYS as İYS Merkezi DB
    
    loop Her Gece
        M34->>Sync: Günlük İzin Değişiklikleri
        Sync->>IYS: API ile Gönder (Add/Delete)
        IYS-->>Sync: Mutabakat Dosyası (Vatandaş İptalleri)
        Sync->>M34: Veritabanını Güncelle
    end
10. Hafta: İzin Yönetimi ve Double Opt-inHaftanın Genel Özeti:Kullanıcı rızasını garanti altına alan Çift Onay (Double Opt-in) mekanizması ve KVKK maskeleme süreçleri işlendi.[Şema 10.1] Double Opt-in Durum MakinesiKod snippet'istateDiagram-v2
    [*] --> FormDolduruldu
    FormDolduruldu --> OnayMailiGonderildi: Tetikleyici
    OnayMailiGonderildi --> Beklemede: Kullanıcı Aksiyonu Bekleniyor
    Beklemede --> Aktif: Linke Tıklandı
    Beklemede --> Silindi: Zaman Aşımı (24sa)
    Aktif --> [*]
11. Hafta: Yüksek Erişilebilirlik ve Kuyruk YönetimiHaftanın Genel Özeti:RabbitMQ kullanılarak asenkron mesaj işleme ve yük dengeleme (Load Balancing) mimarisi kuruldu.[Şema 11.1] Asenkron MimariKod snippet'igraph LR
    User((Kullanıcı)) -->|HTTP Request| API[API Gateway]
    API -->|Mesajı Bırakır| Q
    Q -->|Sırayla Alır| Worker1
    Q -->|Sırayla Alır| Worker2
    Worker1 --> DB[(Veritabanı)]
    Worker2 --> DB
12. Hafta: Raporlama TeknolojileriHaftanın Genel Özeti:Tracking Pixel ve Redirect yöntemleri ile açılma/tıklanma verilerinin analitiği incelendi.[Şema 12.1] Tracking Pixel MantığıKod snippet'isequenceDiagram
    participant User as Kullanıcı Mail Programı
    participant Server as Message34 Rapor Sunucusu
    participant DB as Analitik Veritabanı
    
    User->>Server: Görsel İsteği (GET pixel.png?id=123)
    Server->>DB: Log Yaz (Okundu: ID 123)
    Server-->>User: 1x1 Şeffaf PNG Döndür
13. Hafta: Pazarlama OtomasyonuHaftanın Genel Özeti:Olay güdümlü (Event-driven) otomasyon senaryoları ve kural motorları (Rule Engine) tasarlandı.[Şema 13.1] Sepet Hatırlatma AkışıKod snippet'igraph TD
    A --> B(Zamanlayıcı Başlat: 1 Saat)
    B --> C{Satın Alma Var mı?}
    C -- Evet --> D[Otomasyonu İptal Et]
    C -- Hayır --> E
14. Hafta: API Entegrasyonları ve WebhookHaftanın Genel Özeti:Webhook teknolojisi ile dış sistemlere anlık bildirim gönderimi sağlandı.[Şema 14.1] Webhook Çalışma PrensibiKod snippet'isequenceDiagram
    participant System as Message34
    participant Client as Müşteri Sunucusu (CRM)
    
    Note over System: SMS İletildi Durumu Oluştu
    System->>Client: HTTP POST (Payload: {status: delivered})
    Client-->>System: HTTP 200 OK
    Note over System: İşlem Başarılı Logu
15. Hafta: Test Otomasyonu ve CI/CDHaftanın Genel Özeti:Jenkins pipeline süreçleri ve birim test (Unit Test) uygulamaları gerçekleştirildi.[Şema 15.1] CI/CD Boru HattıKod snippet'igraph LR
    Dev[Geliştirici] -->|Push| Git
    Git -->|Tetikler| Jenkins
    Jenkins -->|1. Derle| Build
    Build -->|2. Test Et| Test
    Test -->|3. Paketle| Docker
    Docker -->|4. Dağıt| Prod[Canlı Ortam]
16. Hafta: Proje Sunumu ve KapanışHaftanın Genel Özeti:Staj süresince elde edilen teknik kazanımlar ve projeler sunuldu.[Şema 16.1] Yetkinlik Kazanım GrafiğiKod snippet'ipie title Staj Sonu Teknik Kazanımlar
    "Backend (Java/Spring)" : 40
    "Veritabanı (SQL)" : 25
    "DevOps & Araçlar" : 20
    "Frontend & UI" : 15
Onaylayan:Yazılım Takım LideriMessage34.com
