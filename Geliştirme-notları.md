# Chipmunk Notlar

## ShapeFilter kullanarak hızlı çarpışma filtreleme

Sincap'ın çarpışmaları göz ardı etmenin iki temel yolu vardır: gruplar ve kategori maskeleri.

Gruplar, karmaşık bir nesnenin parçaları arasındaki çarpışmaları göz ardı etmek için kullanılır. Bir ragdoll buna iyi bir örnektir. Bir kolu gövdeye bağlarken, bunların üst üste gelmesine izin vermesini isteyeceksiniz. Gruplar tam olarak bunu yapmanıza olanak tanır. Aynı gruba sahip şekiller çarpışma oluşturmaz. Yani bir ragdoll'deki tüm şekilleri aynı gruba yerleştirerek onun diğer parçalarıyla çarpışmasını önleyeceksiniz.

Kategori maskeleri, bir nesnenin hangi kategorilere ait olduğunu ve hangi kategorilerle çarpıştığını işaretlemenize olanak tanır.

Örneğin, bir oyunda dört çarpışma kategorisi vardır: oyuncu (0), düşman (1), oyuncu mermisi (2) ve düşman mermisi (3). Ne oyuncular ne de düşmanlar kendi mermileriyle çarpışmamalı, mermiler de diğer mermilerle çarpışmamalı. Ancak oyuncular düşman mermileriyle, düşmanlar da oyuncu mermileriyle çarpışıyor.

![Ekran Resmi 2024-04-27 01 50 30 Orta](https://github.com/setanarut/bulimia/assets/36481442/f7b0b5c4-794e-4904-bb28-29c0ae7329d1)

Bu örnekteki her şeyin duvarlarla çarpıştığını unutmayın. Ayrıca düşmanlar birbirleriyle çarpışıyor.

Varsayılan olarak nesneler her kategoride bulunur ve her kategoriyle çarpışır.

Nesneler birden fazla kategoriye ayrılabilir. Örneğin, kırmızı takım için bir kategoriniz olabilir ve kırmızı oyuncu merminiz olabilir. Yukarıdaki örnekte her nesnenin yalnızca bir kategorisi vardır. Bir nesnede birden fazla kategori kullanıyorsanız, oyununuzun ihtiyaçlarına daha iyi uyacak şekilde özelleştirmek için cpShapeFilteryapıyı ve cpShapeFilterReject()işlevi de değiştirmeyi düşünebilirsiniz.chipmunk_private.h

Varsayılan tür categoriesve maskin , çoğu sistemde 32 bit çözünürlüğe sahip olandır cpShapeFilter. Çalışmak için daha fazla parçaya ihtiyacınız varsa yeniden unsigned inttanımlayabilirsiniz .cpBitmaskchipmunk_types.h

Çarpışma işleyicilerini kullanarak çarpışmaları filtrelemenin son bir yolu vardır. Daha fazla bilgi için [geri aramalar bölümüne](https://chipmunk--physics-net.translate.goog/release/ChipmunkLatest-Docs/?_x_tr_sl=auto&_x_tr_tl=tr&_x_tr_hl=tr&_x_tr_pto=wapp#Callbacks) bakın . Çarpışma çözümleyicileri daha esnek olabilir ancak daha yavaş olabilir. Hızlı çarpışma filtreleme, pahalı çarpışma tespit kodunu çalıştırmadan önce çarpışmaları reddeder, bu nedenle grup veya kategori maskelerinin kullanılması tercih edilir.