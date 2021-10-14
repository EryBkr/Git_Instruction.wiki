## Checkout
* `git checkout [branch or commit name]` komutu ile commitler veya branchler arasında geçiş yapabilirim.
* Geçmiş bir branch ' e ya da commit ' e gittiğimiz de oradayken bir commit işlemi yaptığımızda bulunan noktadan commit'i ya da branch'i dallayacaktır.On u tekrardan `git branch [new branch name] [commit id]` (commit attıysak branch oluşturmadıysak) şeklinde branch haline getirmemiz gerekir aksi takdirde o değişiklik güncel branch'e etki etmez.

## Reset
* `git reset --hard [commit id]` önceki commit e gelip ondan sonraki commitleri siler.Dikkatli kullanılması önerilir.
* `git reset --soft [commit id]` önceki commit e gider fakat yapılan değişiklikler **_staging area_** da durur.(Restore komutu ile staging area dan working directory e alarak dosyayı silip yolumuza devam edebiliriz)
* `git reset --mixed [commit id]` önceki commite döner fakat yapılan değişiklikleri _**working directory**_ e alır.