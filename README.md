# Tarım kredisi eğitim verisi

Miuul tarım kredisi vaka çalışmasının Power BI Service dersinde kullanılan **sentetik** veri.
Gerçek bir bankanın müşterilerini, portföyünü veya politikasını yansıtmaz. Hedef değişken kredi onayıdır, temerrüt değildir.

| Dosya | İçerik |
|---|---|
| `Data/basvurular.csv` | 21.000 kredi başvurusu |
| `Data/model_metrik.csv` | Model performans metrikleri |
| `Data/model_roc.csv` | ROC eğrisi noktaları |
| `Data/temizlik_kaydi.csv` | Veri temizlik kaydı |

Power BI bu dosyaları `https://raw.githubusercontent.com` üzerinden anonim Web kaynağı olarak okur; Service'te ağ geçidi olmadan yenilenir.

> Gerçek kurum verisi herkese açık bir depoya konmaz. Kurumda bu iş SharePoint/OneDrive ve kuruluş hesabıyla yapılır.

Hazırlayan: Özgenur Acun · [linkedin.com/in/ozgenuracun](https://www.linkedin.com/in/ozgenuracun)
