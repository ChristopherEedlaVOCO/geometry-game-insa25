# CI kontrollimine | Katse | Oodatav tulemus | Tegelik tulemus | Selgitus | 
# |-------|-----------------|-----------------|----------| 
# | Korrektne programm | Õnnestub (exit 0) | Õnnestub (exit 0) | Kõik sammud läbitakse, väljund `Geometry Game is running!`. | 
# | Süntaksiviga | Ebaõnnestub | Ebaõnnestub | `SyntaxError: expected ':'` peatab töövoo enne rakenduse käivitamist. | 
# | Käitusaegne viga | Ebaõnnestub | Ebaõnnestub | Süntaks on korras, kuid `Run application` sammus tekib `ZeroDivisionError`. | 
# | Loogikaviga | Ebaõnnestub (ilma testideta ei pruugi) | Õnnestub (valesti) | `width + height` ei põhjusta viga; CI ei märka vale valemit. | 
## Järeldused 
# 1. Milliseid vigu suudab meie CI tuvastada? Praegune CI tuvastab süntaksivead (nt puuduv koolon, vale taane) ning käitusaegsed vead, mis põhjustavad programmi katkemise ja nullist erineva väljumiskoodi (nt `ZeroDivisionError`). 
# 2. Milliseid vigu meie CI veel ei tuvasta? CI ei tuvasta loogika- ja semantilisi vigu (vale valem, valed piirjuhud, oodatust erinev väljund), kui programm siiski lõpetab veakoodita. 
# 3. Miks on vaja üksusteste? Üksustestid kontrollivad konkreetsete funktsioonide ja valemite tegelikku käitumist etteantud sisenditega (nt ristküliku pindala `4 * 5 === 20`), nii et CI suudab kinni püüda ka loogikavead enne `main` harusse jõudmist. 