# FC27 Turnuva

Arkadaşlar arası FC27 ligi: rastgele takım çekilişi, iki ayaklı fikstür, puan tablosu ve tarihli turnuva arşivi.

- Sayfa: `index.html` (GitHub Pages ile yayınlanır, herkes hesapsız görüntüler)
- Veri: `data/league.json` (her kayıt bu dosyaya bir commit olarak yazılır)

## Veri yapısı

- `pool`: çekilişte kullanılan takımlar
- `people`: tüm oyuncular (istatistikler bu kimliklerle tutulur)
- `current`: süren turnuva; `startedAt` fikstür oluşturulduğu an (UTC, ISO 8601)
- `archive`: biten turnuvalar; her birinde `startedAt`, `endedAt`, katılımcılar, takımlar ve tüm skorlar

## Yönetici girişi

Skorları yalnızca depo sahibi girer. Sayfanın altındaki "Yönetici girişi"ne, bu depoya
sadece **Contents: Read and write** izni olan bir fine-grained token girilir. Token yalnızca o
cihazın tarayıcısında saklanır.
