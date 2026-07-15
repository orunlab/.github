# Contributing

## İş akışı

1. Her değişiklik için kısa ömürlü bir branch açın.
2. Bir PR yalnızca tek mantıksal değişiklik içersin.
3. PR açıklamasında neyin, neden değiştiğini ve nasıl test edildiğini yazın.
4. **Bootstrap döneminde başka bir core üyenin review'u zorunlu değildir; yazar kendi kontrolünden sonra merge edebilir.**
5. Güvenlik, erişim yetkileri, üretim altyapısı veya geri dönüşü zor değişikliklerde ikinci core review'u önerilir.
6. Review konuşması açılmışsa merge öncesinde çözün.
7. Küçük veya iteratif değişikliklerde **Squash and merge**, bilinçli commit dizilerinde **Rebase and merge** kullanın.
8. Merge sonrası kaynak branch'i silin.

Branch protection veya required review kuralları ileride etkinleştirilirse GitHub üzerindeki zorunlu kurallar geçerlidir.

## Branch adları

- `feature/<konu>`: yeni özellik
- `fix/<konu>`: hata düzeltmesi
- `docs/<konu>`: dokümantasyon
- `chore/<konu>`: bakım ve yapılandırma

## Güvenlik

Parola, API anahtarı, token, private key, gerçek `.env`, müşteri verisi veya gizli şirket verisi commitlenmez.

Yanlışlıkla secret commitlenirse yalnızca dosyayı silmekle yetinilmez; secret derhal döndürülür ve core ekibe bildirilir.
