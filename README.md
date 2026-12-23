# SSTI ve CSTI: şablon enjeksiyonu açıkları

Sunucu tarafı (SSTI) ve istemci tarafı (CSTI) şablon enjeksiyonunu anlatan 5 sayfalık Türkçe bir yazı.

**[Yazıyı oku (PDF)](SSTI-CSTI.pdf)**

## İçindekiler

- SSTI ve CSTI nedir, nasıl oluşur, aralarındaki fark nedir?
- CSTI örneği: Vue ile hazırlanmış bir alıştırma sayfası
- SSTI örneği: PortSwigger Web Security Academy'deki "Basic server-side template injection" laboratuvarının adım adım çözümü (Ruby, ERB)

## Nasıl önlenir?

- Kullanıcı girdisini şablon metnine eklemeyin; şablona veri olarak verin.
- Kullanıcıların şablon yazması gerekiyorsa kod çalıştıramayan bir şablon dili seçin.
- İstemci tarafında, kullanıcı girdisi içeren HTML'i Vue veya Angular'a şablon olarak derletmeyin.

Örnekler alıştırma ortamlarında yapılmıştır. Bu teknikleri yalnızca izniniz olan sistemlerde deneyin.

## In English

A five-page Turkish write-up on server-side and client-side template injection: how they arise, how they differ, and a worked solution of a PortSwigger lab.
