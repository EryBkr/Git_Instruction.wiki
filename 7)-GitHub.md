## Temel İşlemler
* `git remote add origin [remote address]`  komutu ile sürekli uzak repository adresini yazmaktansa **_origin_** takma adını kullanabiliriz.
* `git remote rename [old_remote_name] [new_remote_name]` komutu ile remote repo ismini değiştirebiliriz.
* `git remote -v` komutu ile remote listesini görebiliriz.
* `git remote remove [remote_name]` komutu ile remote'umuzu silebiliriz.
* `git push [remote name] [branch name]` komutu ile branch imizi uzak sunucumuza gönderebiliriz.

## Push & Pull İşlemleri
* Push işlemi sırasında remote sunucunun son haline sahip değilsek (mevcut branch üzerinde) push işlemi sırasında hata alırız.Bu hatayı çözmek için `git pull origin [branch name]` komutunu kullanıp o şekilde push işlemi yapmamız gerekmektedir.
* Push işlemi sırasında eğer yetkimiz yok ise login olmamızı isteyecektir ve o account'un repository de yetkisi olması gerekmektedir.

## Clone
* `git clone [remote adress]` komutu ile uzak sunucudaki kodları lokalimize alabiliriz.
* Localimize aldığımız hesap mevcut loglara ve branchlere sahip olacaktır.

## Fork & Pull Request
* Fork işlemi başka bir repository da ki kodları kendi repository imize alma işlemidir.
* Fork ladığımız proje üzerinde (ya da yetkimiz olmayan branch e istek yapabilmek için) yaptığımız değişiklikleri ana projeye eklenmesini istersem **_Pull Request_** işleminde bulunmam gerekiyor.