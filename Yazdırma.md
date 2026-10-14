# Yazdırma (PDF)

**Yazdır F12** düğmesi, ekrandaki filtrelerin aynısıyla A4 dikey bir PDF üretir ve yeni sekmede açar. Bu PDF'i oradan yazdırabilir ya da indirebilirsiniz.

![Örnek PDF mizan (örnek veri)](https://raw.githubusercontent.com/mbrksntrk/dolibarr-tdhp-mizan/main/docs/pdf-ornek.png)

## Sayfa düzeni

- **Başlık kutusu** her sayfada tekrarlanır:
  - Dönem ve mizan türü, ör. *01.01.2026 - 31.12.2026 Tarihleri Arası Mizan (Kapanış Dahil)*
  - Şirket unvanı (Kurulum → Şirket/Kuruluş bilgilerinden alınır)
  - *Sayfa No : 1 / 6*
- **Sütunlar:** HESAP KODU · AÇIKLAMA · BORÇ · ALACAK · BAK. BORÇ · BAK. ALACAK. Başlık satırı her sayfada tekrarlanır.
- **Satır biçimi:**
  - Ana hesaplar (100, 102…) kalın, italik, lacivert
  - Grup hesapları (102 10) italik, lacivert
  - Alt hesaplar (102 10 001) düz siyah
  - Hesap kodlarındaki noktalar boşluğa çevrilir ve kodlar düzeye göre girintilenir.
- Sıfır tutarlar boş bırakılır. Sütuna sığmayan uzun hesap adları sığacak şekilde daraltılır.
- Son sayfada **TOPLAM** satırı bulunur. Bu satır, ekrandaki TOPLAM ile aynıdır.

Ekranda doğrudan Ctrl+P ile yazdırırsanız menüler, filtre kutusu ve düğmeler gizlenir, yalnızca tablo basılır. Yine de düzenli bir çıktı için PDF önerilir.
