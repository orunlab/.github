# Contributing

## İş akışı

1. Her değişiklik için kısa ömürlü bir branch açın.
2. Bir PR yalnızca tek mantıksal değişiklik içersin.
3. PR açıklamasında neyin, neden değiştiğini ve nasıl test edildiğini yazın.
4. En az bir başka core ekip üyesinin incelemesini alın.
5. Review konuşmalarını merge öncesinde çözün.
6. Küçük veya iteratif değişikliklerde **Squash and merge**, bilinçli commit dizilerinde **Rebase and merge** kullanın.
7. Merge sonrası kaynak branch'i silin.

## Branch adları

- `feature/<konu>`: yeni özellik
- `fix/<konu>`: hata düzeltmesi
- `docs/<konu>`: dokümantasyon
- `chore/<konu>`: bakım ve yapılandırma

## Güvenlik

Parola, API anahtarı, token, private key, gerçek `.env`, müşteri verisi veya gizli şirket verisi commitlenmez.

Yanlışlıkla secret commitlenirse yalnızca dosyayı silmekle yetinilmez; secret derhal döndürülür ve core ekibe bildirilir.
