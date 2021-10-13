## Gitignore
* Projelerimizde **_Staging Area_** eklenmesini istemediğimiz dosyaları belirlediğimiz bir git dosyasıdır
* `.gitignore` şeklinde tanımlanmaktadır içerisine eklenmesini istemediğimiz klasörüleri ve dosyaları tanımlarız
* `*.txt` şeklinde uzantıya bağlı olarakta iptal edebilirim. `!file.txt` şeklinde ise kabul edilecek txt uzantılı (uzantı burada örnek) dosyaları da belirtebilirim.
* Staging Area ya dana önce aldığımız dosyaları ignore dosyamıza ekleyerek aynı commit üzerinde iptal edemeyiz, bunun için `git update-index --asssume-unchanged [file name]` komutu ile dosyayı staging area ya ekleyebiliriz. (Geri almak istersen `--no-assume-unchanged` parametresiyle kullanmalıyız)
* Framework ve dillere özgü hazır ignore dosyaları mevcuttur

## Gitdiff
* İki commit veya iki branch arasında ki farklılıkları görmemizi sağlayan komut
* `git diff [version 1] [version 2]` şeklinde kullanılır
* `git diff` komutuyla son commit ile working directory kıyaslaması da yapılabilir (son değişiklikleri commit etmemiş olabiliriz)
* Commit edilmemiş değişikleri algılarken yeni eklenen dosyalar eski committe yer almadığı için onları kıyaslayamaz.Kıyaslanmasını istersek `git diff --cached` ile bunu yapabiliriz.

## Restore
* `git restore --staged [file name]` komutu yapılan değişiklikleri staging area dan çıkartabiliriz.Daha sonra `git restore [file name]` ile eski haline gelebiliriz.


