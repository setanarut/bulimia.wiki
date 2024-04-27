# Chipmunk Notlar

## ShapeFilter kullanarak hızlı çarpışma filtreleme



Sincap'ın çarpışmaları göz ardı etmenin iki temel yolu vardır: gruplar ve kategori maskeleri.

Gruplar, karmaşık bir nesnenin parçaları arasındaki çarpışmaları göz ardı etmek için kullanılır. Bir ragdoll buna iyi bir örnektir. Bir kolu gövdeye bağlarken, bunların üst üste gelmesine izin vermesini isteyeceksiniz. Gruplar tam olarak bunu yapmanıza olanak tanır. Aynı gruba sahip şekiller çarpışma oluşturmaz. Yani bir ragdoll'deki tüm şekilleri aynı gruba yerleştirerek onun diğer parçalarıyla çarpışmasını önleyeceksiniz.

Kategori maskeleri, bir nesnenin hangi kategorilere ait olduğunu ve hangi kategorilerle çarpıştığını işaretlemenize olanak tanır.

Örneğin, bir oyunda dört çarpışma kategorisi vardır: oyuncu (0), düşman (1), oyuncu mermisi (2) ve düşman mermisi (3). Ne oyuncular ne de düşmanlar kendi mermileriyle çarpışmamalı, mermiler de diğer mermilerle çarpışmamalı. Ancak oyuncular düşman mermileriyle, düşmanlar da oyuncu mermileriyle çarpışıyor.

| Nesne        | Kategori | Maske (çarpışacaklar) |
|--------------|----------|-----------------------|
| Oyuncu       | 1        | 4,5                   |
| Düşman       | 2        | 2,3,5                 |
| Oyuncu Mermi | 3        | 1,5                   |
| Düşman Mermi | 4        | 2,5                   |
| Duvar        | 5        | 1,2,3,4               |

Bu örnekteki her şeyin duvarlarla çarpıştığını unutmayın. Ayrıca düşmanlar birbirleriyle çarpışıyor.

Varsayılan olarak nesneler her kategoride bulunur ve her kategoriyle çarpışır.

Nesneler birden fazla kategoriye ayrılabilir. Örneğin, kırmızı takım için bir kategoriniz olabilir ve kırmızı oyuncu merminiz olabilir. Yukarıdaki örnekte her nesnenin yalnızca bir kategorisi vardır. Bir nesnede birden fazla kategori kullanıyorsanız, oyununuzun ihtiyaçlarına daha iyi uyacak şekilde özelleştirmek için cpShapeFilteryapıyı ve cpShapeFilterReject()işlevi de değiştirmeyi düşünebilirsiniz.chipmunk_private.h

### Örnek kod

Çarpışmalar bitmask operatörleri kullanarak kategorilere atanır. Bitmask operatörleri için detayli bilgi:  
https://yourbasic.org/golang/bitwise-operator-cheat-sheet/

```Go
var BitmaskPlayer = uint(1)
var BitmaskEnemy = uint(2)
var BitmaskBomb = uint(4)
var BitmaskFood = uint(8)
var BitmaskWall = uint(16)
var BitmaskCollectible = uint(32)
var BitmaskBombRaycast = uint(64)

var FilterPlayer cm.ShapeFilter = cm.NewShapeFilter(0, BitmaskPlayer, cm.ALL_CATEGORIES)
var FilterEnemy cm.ShapeFilter = cm.NewShapeFilter(0, BitmaskEnemy, cm.ALL_CATEGORIES)
var FilterBomb cm.ShapeFilter = cm.NewShapeFilter(0, BitmaskBomb, cm.ALL_CATEGORIES)
var FilterFood cm.ShapeFilter = cm.NewShapeFilter(0, BitmaskFood, cm.ALL_CATEGORIES)
var FilterWall cm.ShapeFilter = cm.NewShapeFilter(0, BitmaskWall, cm.ALL_CATEGORIES)
var FilterCollectible cm.ShapeFilter = cm.NewShapeFilter(0, BitmaskCollectible, cm.ALL_CATEGORIES)

// Explosion raycast must not collide with the bomb itself. &^ is Bitclear (AND NOT) operator
var FilterBombRaycast cm.ShapeFilter = cm.NewShapeFilter(0, BitmaskBombRaycast, cm.ALL_CATEGORIES&^BitmaskBomb)
```