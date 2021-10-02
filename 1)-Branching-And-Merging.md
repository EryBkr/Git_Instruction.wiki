## Branch Nedir
Dal anlamına gelir.Projenin kendisini aslında kopyalar ve ilerleyiş bu dallar üzerinden olur.Bir projede bir çok branch ile ilerlemek çok olağandır.
Branch lerdeki değişiklik diğer branchlere etki etmez (Merge edilmediği sürece).

## Branch Stratejisi
Sabit branch seçenekleri oluşturularak (Test Branch i gibi) sorumluluklara göre ilerlenebilir

## Branching
* `git add [file name]` dosyalar üzerinde değişiklik yaptığımız zaman onları staging area ya eklememiz gerekiyor.Ekleyeceğimiz dosyaların isimlerini yazabileceğimiz gibi _.(nokta)_ ile de tüm dosyaları ekleyebiliriz
* `git commit -m [message]` komutu ile staging area ya eklediğimiz değişiklikleri kayıt ediyoruz. `-m` parametresi mesaj gireceğimizi belirtmektedir
`git log` komutu ile o branch e ait geçmiş commitleri görebilmekteyiz
* `git branch` komutu ile mevcut branch leri görüntüleyebiliriz. `git branch [branch name]` komutu ile yeni bir branch oluşturabiliriz
* `git checkout [branch name]` ile mevcut bir branch e geçiş yapabiliriz.Hangi branch teyken oluşturduysak bu branch onun commitlerine sahip olacaktır
* Daha kısa log gösterimi için `git log --oneline` komutunu kullanabiliriz. Okunabilirliği arttıracaktır

## Merging