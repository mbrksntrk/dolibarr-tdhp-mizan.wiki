# SSS

**Bir hesap mizanda görünmüyor.**
Hesabın seçilen dönemde hareketi olmayabilir; hareketi olmayan hesaplar listelenmez. Hareketi varsa hesabın `Üst hesap` alanının dolu olduğundan emin olun (bkz. [Kurulum](Kurulum)).

**PDF'te Türkçe karakterler bozuk.**
PDF, Dolibarr ile gelen DejaVu fontunu kullanır. `includes/tecnickcom/tcpdf/fonts` klasöründe `dejavusanscondensed*` dosyalarının bulunduğundan emin olun.

**Toplam borç ile toplam alacak tutmuyor.**
Büyük defterde dengesiz kayıt olabilir ya da filtreler bazı hesapları dışarıda bırakıyor olabilir. Filtreleri temizleyip yeniden deneyin.

**Kapanış hariç seçeneği hangi kayıtları dışarıda bırakır?**
Belge türünde (`doc_type`) *clos* geçen kayıtları.
