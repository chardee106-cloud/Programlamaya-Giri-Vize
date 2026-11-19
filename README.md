**Proje Özeti: Türk Masalları Web Portalı**

Programlamaya Giriş dersi kapsamında geliştirilen bu proje, geleneksel sözlü anlatı kültürümüzün seçkin örneklerini modern web teknolojileriyle buluşturan etkileşimli bir **Türk Masalları** derlemesidir.

**Sayfa İçeriği ve Öne Çıkan Özellikler:**

* **Masal Külliyatı ve Görseller:** Pertev Naili Boratav, Tahir Alangu, Eflatun Cem Güney gibi usta derlemecilerin kaynaklarından alınan 9 farklı Türk masalı (İnatçı Horoz, Keloğlan ile Köse, Padişahın Üç Oğlu vb.), kendilerine özel illüstrasyonlar ve geleneksel tezhip çerçeve detaylarıyla sunulmuştur.


* **Etkileşimli Okuma Deneyimi:** Kullanıcılar masal başlıkları arasında anlık arama yapabilir, **"Masal Seç"** butonu ile rastgele bir masala yönlendirilebilir ve açılır-kapanır kart yapısı sayesinde masalları okuma modunda inceleyebilirler.


* **Atmosfer ve Tema Desteği:** Sayfada gece/gündüz modu geçişi, masalsı temayı destekleyen özel yıldız imleç (cursor) tasarımı ve isteğe bağlı açılıp kapatılabilen arka plan müziği yer almaktadır.


* **Kaynakça ve Okur Defteri:** Sayfa sonunda her masalın akademik kaynağını içeren bir kaynakça bölümü ile ziyaretçilerin isimlerini bırakarak etkileşime geçebileceği bir **Okur Defteri** formu bulunmaktadır.



**Teknik Yapı ve Dosya Mimarisi:**
Kod okunabilirliğini artırmak, bakımı kolaylaştırmak ve modern web geliştirme standartlarına uyum sağlamak amacıyla başlangıçta tek bir dosya halinde kurgulanan yapı üç ayrı temel katmana bölünmüştür:

* **HTML (`index.html`):** Sayfanın iskeletini, masal kartları konteynerini, kaynakça ve okur defteri bölümlerini barındırır.


* **CSS (`style.css`):** Renk paletlerini, gece/gündüz modu değişkenlerini, tezhip motifli okuma alanlarını, duyarlı (responsive) ızgara yapılarını ve özel imleç tasarımlarını yönetir.


* **JavaScript (`script.js`):** Masal ve kaynakça verilerinin dinamik olarak ekrana basılmasını, Türkçe karakter uyumlu arama filtresini, rastgele masal seçimini, ses kontrolünü ve form doğrulama işlemlerini yürütür.
