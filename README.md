# VBO Yaz Kampı 2026: Pandas ile Veri Analizi

Bu depo (repository), Veri Bilimi Okulu (VBO) 2026 Yaz Kampı kapsamında Pandas kütüphanesi kullanılarak gerçekleştirilen veri analizi pratik ve ödev dosyalarını içermektedir. Projede, Kaggle üzerinde yer alan **Brezilya E-Ticaret Veri Seti (Olist)** kullanılmıştır.

**Sunum adresi:** https://cemalcici.github.io/vbo-summer-camp-2026-presentation/

## Proje Amacı ve İçerik

Çalışmalar kapsamında, e-ticaret verileri üzerinden sipariş alışkanlıkları, teslimat süreleri, eyalet bazlı analizler ve gelir optimizasyonu gibi gerçek dünya senaryolarına yönelik analizler yapılmıştır.

Depo içerisinde yer alan temel dosyalar ve klasörler şunlardır:

* **[01_pratik_baslangic.ipynb](01_pratik_baslangic.ipynb)**: Canlı ders pratik uygulaması için hazırlanan başlangıç notebook dosyasıdır. Bu çalışmada "Hangi ürün kategorisi en çok gelir getiriyor?" sorusuna yanıt aranmaktadır. Katılımcıların doldurması için yönergeler ve `# TODO` alanları barındırır.
* **[data/](data/)**: Analizlerde kullanılan veri setlerini barındıran dizindir.

## Veri Seti Hakkında

Analizlerde Brezilya'nın en büyük pazaryerlerinden biri olan Olist'e ait gerçek (anonimleştirilmiş) sipariş verileri kullanılmıştır. `data/` klasöründe yer alan tablolar aşağıda listelenmiştir:

* `olist_customers_dataset.csv`: Müşteri bilgilerini ve bağlı oldukları eyaletleri içerir.
* `olist_geolocation_dataset.csv`: Brezilya posta kodlarına ait coğrafi konum bilgilerini barındırır.
* `olist_order_items_dataset.csv`: Sipariş edilen ürünlerin fiyat, kargo ve satıcı bilgilerini tutar.
* `olist_order_payments_dataset.csv`: Sipariş ödeme yöntemleri ve taksit sayıları gibi bilgileri içerir.
* `olist_order_reviews_dataset.csv`: Müşteri değerlendirme ve yorum puanlarını barındırır.
* `olist_orders_dataset.csv`: Sipariş durumu, satın alma ve teslimat zaman damgalarını içerir.
* `olist_products_dataset.csv`: Ürünlerin boyut, ağırlık ve kategori bilgilerini saklar.
* `olist_sellers_dataset.csv`: Satıcıların konum bilgilerini tutar.
* `product_category_name_translation.csv`: Portekizce ürün kategorilerinin İngilizce karşılıklarını içerir.

## Gereksinimler ve Kurulum

Notebook dosyalarını yerel bilgisayarınızda çalıştırmak veya Google Colab üzerinde açmak için aşağıdaki adımları takip edebilirsiniz:

1. **Python ve Kütüphaneler**: Projede temel olarak `pandas` kütüphanesi kullanılmıştır. Google Colab varsayılan sürümü olan `pandas 2.2.2` veya üzeri bir sürüm kullanılması önerilmektedir.
2. **Çalıştırma**: Jupyter Lab, Jupyter Notebook veya VS Code kullanarak `.ipynb` uzantılı dosyaları açabilir ve hücreleri sırasıyla çalıştırabilirsiniz.

Veri yükleme hücreleri, doğrudan GitHub üzerindeki veri bağlantılarını kullanacak şekilde yapılandırılmıştır. Bu sayede yerel ortamda herhangi bir veri indirme işlemi yapmadan da analizlere hızlıca başlayabilirsiniz.
