## CRUD
Базовый набор команд для манипуляции коллекцией
* `Create(ID, Instance)` => `Created(ID, Instance)`
* `Read`
  * `Find(ID)` => `Found(ID, Instance)` | `NotFound(ID)`
  * `FindAll` => `AllFound(Index[ID, Instance])`
  * `Count` => `Counted(size)`
* `Update(ID, Instance)` => `Updated(ID, oldInstance, newInstance)`
* Delete(ID) => `Deleted(ID, Instance)`

## +Query API
* `Find(Query)` => `Found()`

## +Batch
* `CreateAll(Index[ID, Instance])` => `AllCreated(Index[ID, Instance])`
* `DeleteAll()` => `AllDeleted()`
* `ReplaceAll(Index[ID, Instance])` (= `DeleteAll` + `CreateAll`) => `AllReplaced(Index[ID, Instance])`

We are here
*** 

## +Recons
* CompareToIncoming(`Index[ID, Instance]`) => `Commit(List[Event])`
* CompareToExisting(Index[ID, Instance]) => `Commit(List[Event])`

## +Verification
Верификация выполняется по требованию, но может быть добавлена в `Drains`.
* `Verify()` => `Justified` | `Failed(Index[ID, List[Conflict]])`
* => `Lost` | `Restored` - можно отдельно генерировать или хранить события потери и восстановления верификации

## +Versioning
Частный случай CRUD, но с мета-данными для интерпретации истории

* `Move(oldID, newID)` - изменение ID, история останется общей
* `Copy(oldID, newID)` - создание копии по ID, история общая но копия не будет получать новые события

* `Split(...)` => `Splitted(...)` Копирование инстансов из существующего, события исходного ID будут передаваться новому ID
* `Merge(...)` => `Merged(...)` слияние инстансов в один. Их состояние и общая история могут стать неконсистентными

* `Join(...)` - присоединение к потоку событий. Все события из группы выполняются перед событиями субъекта подключения.
* `Leave(...)` - отключение от потока событий.

* `Commit (Tx, message, List[Create|Update|Delete|Move|Split|Merge], isVerified)` - единица сохранения целостности
* `Rollback(Tx)` - откат коммита (в теории возможно откатывать не только открытые коммиты, но и завершенные)

* `Tag` - проставление/перемещение метки для ссылок снаружи. По-сути это закрепленный и именованный инстанс домена.
