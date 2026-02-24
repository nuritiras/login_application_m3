# Flutter Login Formu Uygulaması

Bu proje, Flutter'da form yönetimi, kullanıcı girişi doğrulama (validation) ve temel widget kullanımlarını gösteren basit ve etkili bir giriş sayfası örneğidir.

### 🚀 Özellikler

* **Form Doğrulama:** Boş bırakılan alanlar, geçersiz e-posta formatı ve kısa şifreler için anlık uyarılar.
* **Stateful Widget:** Dinamik form durumu yönetimi.
* **Geri Bildirim:** Başarılı giriş sonrası `SnackBar` ile kullanıcıya bilgi verme.
* **Güvenli Giriş:** Şifre gizleme (`obscureText`) özelliği.

### 🛠 Kullanılan Teknolojiler ve Yapılar

* **Form & TextFormField:** Veri girişi ve kontrolü için.
* **GlobalKey<FormState>:** Formun durumunu dışarıdan kontrol etmek ve doğrulamak için.
* **Material 3:** Modern ve güncel tasarım bileşenleri.

### 📋 Kurulum

Projeyi yerel makinenizde çalıştırmak için şu adımları izleyin:

1. Bu repository'yi klonlayın veya kodu kopyalayın.
2. Terminalden bağımlılıkları yükleyin:
```bash
flutter pub get

```


3. Uygulamayı çalıştırın:
```bash
flutter run

```



### 📸 Ekran Görüntüsü Yapısı

Uygulama temel olarak şu hiyerarşiyi takip eder:

* **AppBar:** "Login" başlığı.
* **Body:** * E-posta Girişi (Validator içeren TextFormField)
* Şifre Girişi (Karakter sınırlamalı TextFormField)
* Giriş Butonu (FilledButton)



---

**Hazırlayan:** [Nuri TIRAŞ](https://www.google.com/search?q=https://tirasnuri.blogspot.com)

---
