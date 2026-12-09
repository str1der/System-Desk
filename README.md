# Python ve Tkinter Öğrenme Projesi 

## Proje: SystemDesk – Infrastructure Management Tool
Python ve Tkinter tabanlı, Windows, macOS ve Linux üzerinde çalışabilecek bir sistem yönetim uygulaması geliştireceğiz.

İlk aşamada sunucu envanteri ve bağlantı kontrolleri yapacak. İlerleyen aşamalarda SSH, PowerShell, Active Directory, Exchange ve vCenter entegrasyonları ekleyebileceğiz.

### Kullanacağımız teknolojiler

| Teknoloji | Kullanım amacı |
| :--- | :--- |
| Python | Uygulama çekirdeği |
| Tkinter | Grafik kullanıcı arayüzü |
| ttk | Arayüz bileşenleri |
| SQLite | Yerel veritabanı |
| OOP | Nesne yönelimli mimari |
| Socket | TCP port kontrolleri |
| Subprocess | İşletim sistemi komutları |
| Threading | Arka plan işlemleri |
| Paramiko | SSH bağlantıları |
| Logging | Uygulama logları |
| PyInstaller | Çalıştırılabilir paket oluşturma |
| Git | Versiyon kontrolü |

### Proje mimarisi

PHP MVC projemizde olduğu gibi burada da bütün kodları tek dosyaya yazmayacağız. Ancak mimariyi başlangıçta gereksiz karmaşıklaştırmadan, öğrendikçe geliştireceğiz.

Nihai hedefimiz şu dizin yapısı:

### Proje Yapısı

| Yapı | Açıklama |
| :--- | ---: |
| 📁 **SystemDesk/** | |
|     📄 `app.py` | Uygulama giriş noktası |
|     📁 **core/** | Uygulama çekirdeği |
|         📄 `application.py` | Ana uygulama sınıfı |
|         📄 `database.py` | Veritabanı bağlantısı |
|         📄 `config.py` | Yapılandırma |
|     📁 **models/** | Veri modelleri |
|         📄 `server.py` | Sunucu modeli |
|     📁 **repositories/** | Veritabanı işlemleri |
|         📄 `server_repository.py` | Sunucu CRUD işlemleri |
|     📁 **services/** | İş mantığı |
|         📄 `network_service.py` | Ping, DNS ve TCP |
|         📄 `ssh_service.py` | SSH işlemleri |
|     📁 **views/** | Tkinter arayüzleri |
|         📄 `dashboard.py` | Ana ekran |
|         📄 `inventory.py` | Sunucu envanteri |
|     📁 **components/** | Tekrar kullanılabilir bileşenler |
|     📁 **data/** | SQLite veritabanı |
|     📁 **logs/** | Log dosyaları |
|     📁 **tests/** | Birim testleri |
|     📄 `README.md` | Proje dokümantasyonu |
|     📄 `requirements.txt` | Bağımlılıklar |

### Bu kodda öğreneceğimiz ilk kavramlar

| Kod | Görevi |
| :--- | :--- |
| `import` | Modülün içe aktarılması |
| `as tk` | Modüle takma isim verilmesi |
| `tk.Tk()` | Ana pencere nesnesinin oluşturulması |
| `title()` | Nesnenin metodunun çağrılması |
| `geometry()` | Pencere boyutunun belirlenmesi |
| `minsize()` | Minimum pencere boyutu |
| `mainloop()` | Olay döngüsünün başlatılması |