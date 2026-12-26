# Vaka Çalışması (Case Study) Yayınlama Rehberi

Bu klasör (`case_study_export/`), harici bağımlılık gerektirmeyen, tamamen statik ve anonimleştirilmiş bir vitrin paketidir. Aşağıdaki yöntemlerden herhangi biriyle **2 dakika içinde** herkese açık (public) bir URL elde edebilirsiniz.

> **Önemli:** Ana bitirme projesi deponuzu gizli (private) tutmaya devam edin. Yalnızca bu `case_study_export/` klasörünün içeriğini yayınlayın.

---

## Yayın Öncesi Gizlilik Kontrol Listesi (KVKK & Güvenlik)

Yayınlamadan önce 30 saniyelik hızlı kontrol:
- [ ] Gerçek öğrenci adı, T.C. kimlik numarası, okul veya kurum adı bulunmuyor (yalnızca anonim `OGR-...` kodları kullanılıyor).
- [ ] Yerel bilgisayar dosya yolları (kullanıcı dizini veya masaüstü yolları), IP adresleri veya veritabanı dosyaları (`.db`, `.dat`) klasör içinde yer almıyor.
- [ ] API anahtarları, token'lar veya gizli depo (private repo) bağlantıları bulunmuyor.
- [ ] Klasörde yalnızca `index.html`, `assets/*.svg` dosyaları (ve isteğe bağlı olarak bu rehber) bulunuyor.

---

## Seçenek A: Netlify Drop (En Hızlı — ~30 Saniye)

Hesap oluşturmadan veya terminal kullanmadan sürükle-bırak ile anında yayınlayın:

1. Tarayıcınızda **[app.netlify.com/drop](https://app.netlify.com/drop)** adresini açın.
2. Bilgisayarınızdaki `case_study_export` klasörünü doğrudan tarayıcıdaki yükleme alanına sürükleyip bırakın.
3. Yaklaşık 10–15 saniye içinde size `https://rastgele-isim.netlify.app` biçiminde canlı bir URL verilecektir.
4. *(İsteğe bağlı)* Ücretsiz bir Netlify hesabıyla giriş yaparak **Site configuration → Change site name** üzerinden bağlantıyı özelleştirebilirsiniz (ör. `akilli-sinav-analizi.netlify.app`).

---

## Seçenek B: GitHub Pages (Ana Repo Gizli Kalarak)

Ana projenizin kodlarını gizli tutarken, yalnızca bu statik sunumu herkese açık bir GitHub Pages adresinde yayınlayabilirsiniz:

1. GitHub'da **yeni ve herkese açık (Public)** bir depo oluşturun (örneğin `akilli-sinav-vaka-calismasi`).
   - *Not: Ana tez/proje deponuzu **Public yapmayın**, bu yeni depoyu yalnızca vitrin sayfası için kullanın.*
2. Depo sayfasında **Add file → Upload files** seçeneğine tıklayın.
3. `case_study_export/` klasörünün **içindeki** `index.html` dosyasını ve `assets/` klasörünü yükleyip **Commit changes** butonuna basın (`README_DEPLOY.md` dosyasını yüklemenize gerek yoktur).
4. Depo ayarlarına gidin: **Settings → Pages**.
5. **Build and deployment → Source** kısmında **Deploy from a branch** seçin, dal olarak **main** ve klasör olarak **/ (root)** belirleyip **Save** butonuna tıklayın.
6. 1–2 dakika içinde sayfanız `https://<kullanici-adiniz>.github.io/akilli-sinav-vaka-calismasi/` adresinde yayına alınacaktır.

---

## Seçenek C: Vercel (CLI veya Web Arayüzü)

### Terminal (Vercel CLI) ile:
1. Terminalde `case_study_export` klasörüne geçin:
   ```bash
   cd case_study_export
   ```
2. Aşağıdaki komutu çalıştırın (kurulu değilse otomatik indirir):
   ```bash
   npx vercel --prod
   ```
3. Gelen sorularda varsayılan ayarları onaylayın (`Enter`). İşlem tamamlandığında terminalde herkese açık `https://....vercel.app` bağlantısı görüntülenecektir.

### Web Arayüzü ile:
1. **[vercel.com](https://vercel.com)** hesabınıza giriş yapın.
2. Seçenek B'deki gibi yalnızca `case_study_export` içeriğini barındıran depoyu **Add New → Project** üzerinden içe aktarın.
3. Framework Preset olarak **Other** (statik HTML) bırakın ve **Deploy** butonuna tıklayın.

---

## Yerel Önizleme

Yayınlamadan önce tarayıcıda kontrol etmek için `case_study_export/index.html` dosyasına çift tıklayarak doğrudan açabilirsiniz. Tüm görseller gömülü SVG formatında olduğundan internet bağlantısı olmadan da eksiksiz görüntülenir.
