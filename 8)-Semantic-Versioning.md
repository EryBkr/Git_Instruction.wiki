## Local Repository
* `git tag -a v1.0.0 -m "Description"` annotated tag işlemi için bu komutu kullanmaktayız.(Version numarası dışarıdan girilir örnek olması için örnekte girilmiş olarak verdim)
* `git tag` komutu ile bütün tagleri görebilirim
* `git tag v1.1.0-lw` komutu ile lightweight tag işlemini gerçekleştirebiliriz.
* `git show [tag name]` komutu ile tag detaylarını görebiliriz. Annotated ile LW tag arasında ki fark birisinin yorumlu diğerinin yorumsuz olmasıdır.
* `git tag -d [tag name]` komutu ile mevcut etiketi kaldırabiliriz
* `git tag [tag name] [commit id]` komutuyla diğer commitlerimizi tag leyebiliriz.
* `git checkout [tag name]` komutu ile o tag ler arası geçiş yapabiliriz.

## Remote Repository
* `git push origin master [tag name]` komutu ile var olan tag'a ait çalışmamı pushlayabilirim.
* `git push origin -d [tag name]` komutuyla uzak sunucudaki gerekli tag i silebiliriz.