## Branch Nedir
Dal anlamına gelir.Projenin kendisini aslında kopyalar ve ilerleyiş bu dallar üzerinden olur.Bir projede bir çok branch ile ilerlemek çok olağandır.
Branch lerdeki değişiklik diğer branchlere etki etmez (Merge edilmediği sürece).

## Branch Stratejisi
Sabit branch seçenekleri oluşturularak (Test Branch i gibi) sorumluluklara göre ilerlenebilir

## Branching
* `git add [file name]` dosyalar üzerinde değişiklik yaptığımız zaman onları staging area ya eklememiz gerekiyor.Ekleyeceğimiz dosyaların isimlerini yazabileceğimiz gibi _.(nokta)_ ile de tüm dosyaları ekleyebiliriz
* `git commit -m [message]` komutu ile staging area ya eklediğimiz değişiklikleri kayıt ediyoruz. `-m` parametresi mesaj gireceğimizi belirtmektedir
`git log` komutu ile o branch e ait geçmiş commitleri görebilmekteyiz (`git log [branch name]` ile bulunduğumuz branch in dışındaki bir branch in loglarını da görebiliriz)
* `git branch` komutu ile mevcut branch leri görüntüleyebiliriz. `git branch [branch name]` komutu ile yeni bir branch oluşturabiliriz
* `git checkout [branch name]` ile mevcut bir branch e geçiş yapabiliriz.Hangi branch teyken oluşturduysak bu branch onun commitlerine sahip olacaktır
* Daha kısa log gösterimi için `git log --oneline` komutunu kullanabiliriz. Okunabilirliği arttıracaktır

## Merging
* Merge işlemi bulunan branch ile istenilen branch i birbirine ekleme işlemidir. `git merge [branch name]` şeklinde uygulanır.
* Branch hiyerarşini görebilmek için `git log --all --decorate --oneline --graph` komutu kullanılabilir.
* Bir kaç branch in merge edildiği bir branch in log çıktısı merge sırasına göre değil commit zamanlarına göre sıralanır.
* `git branch -d [branch name]` ile belirtilen branch i silebiliriz.

## Head Kavramı
* Head kavramı üzerinde işlem yapılan commit i ve branch i temsil etmektedir.

## Merge Türleri
### Fast Foward Merge
* Birleştirilecek olan branch oluştuktan sonra ana branch üzerinde hiç commit atılmamış ise bu merge tekniği **_Fast Foward Merge_** ile gerçekleşir.
* `--no-ff` `-ff` gibi parametrelerle manipüle edilebilir.
### 3 Way Merge
* Fast Forward Merge 'ten ziyade yeni branch oluştuktan sonra da ana branch üzerinde değişiklik yapılmış ise uygulanan Merge tekniğidir.
* Conflicts oluşma ihtimali vardır.
