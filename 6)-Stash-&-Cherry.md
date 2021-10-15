## Stash
* Yarım bırakmamız gereken commit veya branch lerde uygulamamız gereken bir işlemdir.(Yarım branch ya da commit sağlıklı değildir)
* `git stash` komutu ile birlikte artık diğer branchlerimize geçiş yapabiliriz.Mevcut değişikliğimiz kaydedildi ve commit atmamış olduk.
* `git stash list` komutu ile stash listesini görüntüleyebiliriz.
* `git stash apply [stash id]` ile yapılan değişiklikleri tekrardan görüntüleyebiliriz.
* `git stash save "Description"` şeklinde _**stash**_ açıklaması ekleyebiliriz.
* `git stash drop` ile son stash silinebilir.

## Cherry
* Bir branch teki commiti diğer branch teki commite ekleme işlemidir.
* Öncelikle yapılan değişikliklerin bulunmasını istediğimiz branch e gidip `git cherry-pick [commit id]` komutu ile committeki değişiklikleri bulunduğumuz branch e aktarmamız gerekmektedir.Sadece o committeki değişiklikler aktarılacaktır.