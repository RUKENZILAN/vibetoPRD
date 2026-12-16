# Vibe-to-PRD

[English](README.md) | **Türkçe**

Tek cümlelik bir ürün fikrini yapılandırılmış bir ürün dokümanına dönüştürür: keşif notları, PRD, kullanıcı hikayeleri, teknik mimari, risk analizi ve eleştirel değerlendirme.

![Vibe-to-PRD, örnek projeyi gösteren Türkçe arayüz](docs/screenshot-tr.png)

*Ekran görüntüsünde, formatı göstermek için elle yazılmış yerleşik örnek proje yer alıyor.*

## Neden

Tek bir "bana PRD yaz" komutu, denetlenmesi zor uzun bir metin üretir. Vibe-to-PRD işi bir ürün ekibi gibi böler: her adımın tek bir rolü, sabit bir çıktı yapısı ve yalnızca ihtiyaç duyduğu bağlam vardır.

## Ajan hattı

```mermaid
flowchart LR
  I([Fikir]) --> D[Keşif] --> P[PRD]
  P --> S[Hikayeler]
  P --> A[Mimari]
  A --> R[Riskler]
  S --> V[Denetçi]
  R --> V
```

| Ajan | Çıktı |
|---|---|
| Keşif | Problem, personalar, kuzey yıldızı metriği, riskli varsayımlar ve test yöntemleri |
| PRD | Hedefler, kapsam dışı, başarı metrikleri, önceliklendirilmiş gereksinimler, yayın planı |
| Hikaye | Epicler, kullanıcı hikayeleri, kabul kriterleri, hikaye puanları |
| Mimari | Sistem katmanları, alternatifleriyle teknoloji seçimleri, veri modeli, yapay zekâ değerlendirmesi ve koruma sınırları |
| Risk | Olasılık/etki matrisi, önlemler, erken uyarı göstergeleri, durdurma kriterleri |
| Denetçi | Puanlar, çelişkiler ve eksikler, sonraki adımlar |

Hikaye ve mimari ajanları paralel çalışır.

## Özellikler

- **İzlenebilirlik:** Kullanıcı hikayesi olmayan gereksinimler işaretlenir. Bu hesap modele değil koda aittir.
- **Bölüm bazlı revizyon:** "MVP kapsamını daralt" gibi bir talimat verilir; o bölüme doğrudan bağlı bölümler "güncel değil" olur.
- **Kaldığı yerden devam:** Üretim durdurulabilir veya hata sonrası yalnızca eksik adımlar çalıştırılabilir.
- **Dışa aktarma:** Markdown indirme, panoya kopyalama ve backlog araçları için hikaye CSV'si.
- **Türkçe ve İngilizce:** Arayüz, örnek ve yeni dokümanlar için tek düğme. Kayıtlı dokümanlar üretildikleri dilde kalır.
- **Kişiye özel geçmiş:** Giriş yapmış her kullanıcının projeleri kendi alanında saklanır.

## Nasıl kuruldu

Derleme adımı olmayan, sade JavaScript ve CSS ile yazılmış tek bir HTML dosyası. [Claude](https://claude.ai) artifact'i olarak çalışır ve onun çalışma zamanını kullanır:

| Yetenek | Kullanım amacı |
|---|---|
| `sample` | Sayfayı açan kişinin Claude hesabıyla, yapılandırılmış JSON çıktılı model çağrıları |
| `db` + `user` | Kullanıcıya özel proje geçmişi |
| `downloads` | Markdown ve CSV dosyaları |

Tasarım kararları:

- Her ajanın yanıtı JSON olarak ayrıştırılır ve ana listesi kontrol edilmeden kabul edilmez.
- Model çıktısı ekrana basılmadan önce HTML kaçışından geçer.
- Fikir modele veri olarak verilir; içindeki komutlara uyulmaması istenir.
- Elektronik tablo formülü gibi başlayan CSV hücreleri etkisizleştirilir.

## Çalıştırma

Canlı üretim için Claude artifact çalışma zamanı gerekir. Kendi kopyanı çalıştırmak için `index.html` dosyasını Claude'a ver ve `sample`, `db`, `user`, `downloads` yetenekleriyle artifact olarak yayınlamasını iste.

`index.html` doğrudan tarayıcıda açılırsa yalnızca arayüz ve örnek proje görünür. Başka bir ortamda çalıştırmak için `window.claude` çağrılarının kendi backend'inle değiştirilmesi gerekir.

## Sınırlamalar

- Çıktı bir ilk taslaktır. Varsayımları, tahminleri ve yasal riskleri kullanmadan önce doğrula.
- Çıktı kalitesi için henüz otomatik bir değerlendirme yok; denetçi ajan da bir modeldir.
- Her üretim, sayfayı açan kişinin Claude kullanım hakkından harcar.

## Yol haritası

- Kendi backend'i olan bağımsız sürüm
- Prompt değişikliklerinde çıktı kalitesini ölçmek için sabit bir test fikri seti
- Denetçi önerilerini tek tıkla uygulama

  <img width="2400" height="1800" alt="screenshot-tr" src="https://github.com/user-attachments/assets/40776382-68e8-4b6b-bafe-0b113664e5fe" />

