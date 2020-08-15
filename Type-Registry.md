Приложение для работы с системой типов как с модулем.
# Roadmap
## PoC
CRUD+ для ADT[Thing]
  * Type
  * Abstract
  * OnlyOne

Начальное наполнение
  * Thing
  * Abstract
  * Type
  * OnlyOne
  * Algebraic
  * Plain
    * Bool
    * Text
    * Number
    * Date/Time/Datetime
    * UUID
  * ADT[NumberSize]
  * ADT[NumberFormat]
  * List
  * Index
  * Field
  * ADT[Ref]
    * Instance
    * ADT[ID]

Реализованы: наследование, объединение в ADT, валидация полей по Type в Instance.

Осталось:
* Encoder/Decoder[ADT]
* Module[ADT[Thing]]
* перемещение (rename)
* контракты
* первоначальное наполнение в виде дампа
  * json
  * DB
* UI

## MVP
* Ref[Thing] в TypeSystem, Algebraic, List, Index
* Возможно сделать Ref[Thing] насквозь - в Instance, Field?
* отделить имена от Field и Thing? - тогда rename через Put не получится
* Recons в дополнение к CRUD+Batch
* ScalaTypes как синонимы в TypeSystem

## Product
* версионирование
* маппинги
* конфиги и контекст Config => Context, (RequestContext, CommandContext, Command) => (CommandContext, Event)?
* реконс с валидацией