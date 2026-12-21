# Sosyal Alan – Sosyal Medya Uygulaması

Flutter arayüzü, FastAPI servisi ve Microsoft SQL Server veritabanı kullanan ders projesi.

## Proje bileşenleri

- `frontend/`: Flutter uygulaması (web ve mobil arayüz)
- `backend/`: FastAPI REST API
- `sql/`: Veritabanı şeması, örnek veriler, trigger, stored procedure ve transaction örnekleri

## 1. Veritabanını hazırlama

1. SQL Server Express ve SQL Server Management Studio (SSMS) kurulu olmalı.
2. `backend/database.py` içindeki `CONNECTION_STRING` değerinde sunucu adının bilgisayarındaki SQL Server instance adıyla aynı olduğunu kontrol et. Varsayılan değer `localhost\\SQLEXPRESS01`.
3. SSMS üzerinden sırasıyla şu dosyaları çalıştır:
   - `sql/tablo_schema.sql`
   - `sql/veri_eklenmesi.sql`
   - `sql/triggers.sql`
   - `sql/stored_procedures.sql`
4. `sql/transactions.sql` eğitim amaçlı COMMIT/ROLLBACK örnekleri içerir. Örnek kayıtlarla denemek istersen ayrı olarak çalıştır.

## 2. Backend'i başlatma (Windows)

Komut İstemi veya PowerShell'i `backend` klasöründe aç:

```powershell
py -m venv .venv
.venv\\Scripts\\activate
py -m pip install -r requirements.txt
py -m uvicorn main:app --reload --host 127.0.0.1 --port 8000
```

API kontrolü: `http://127.0.0.1:8000/`

Swagger arayüzü: `http://127.0.0.1:8000/docs`

> `pyodbc` bağlantısı için Windows'ta Microsoft ODBC Driver 17 for SQL Server da kurulu olmalı. SQL Server bağlantısı kurulamazsa önce instance adını ve ODBC sürücüsünü kontrol et.

## 3. Flutter uygulamasını başlatma

Yeni bir terminalde `frontend` klasörüne geç:

```powershell
flutter pub get
flutter run -d chrome
```

Web sürümünü derlemek için:

```powershell
flutter build web
```

Backend adresi `frontend/lib/main.dart` içindeki `kBaseUrl` sabitinden ayarlanır. Uygulama ve API aynı bilgisayarda çalışırken varsayılan `http://127.0.0.1:8000` adresi kullanılabilir.

## 4. Sunum öncesi kontrol listesi

- SQL Server çalışıyor ve `SocialMedia` veritabanı oluşturulmuş olmalı.
- API terminalinde bağlantı hatası olmamalı; `/docs` sayfası açılmalı.
- Önce backend, sonra Flutter uygulaması başlatılmalı.
- Giriş, tüm gönderiler, takip akışı, gönderi paylaşma, beğenme, silme, takip etme ve profil ekranları sırayla denenmeli.
- Sunumda gerçek kullanıcı verileri yerine örnek/test verileri kullanılmalı.

## Notlar

Bu sürümde arayüz yenilenmiş; giriş/kayıt, akış, gönderi paylaşma, takip ve profil işlevlerinin mevcut API bağlantıları korunmuştur. Uygulama yerel ders projesi olarak hazırlanmıştır; gerçek kullanıcılarla internete açılmadan önce parola saklama, yetkilendirme, CORS ve gönderi silme sahiplik kontrolleri güvenli hale getirilmelidir.
