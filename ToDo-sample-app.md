Попытка сделать приложение на примере ToDo.

# Контракты
Контракт - это пары `command[T](args) -> event[T](value)` + ошибки в конце. Элементы:
* `command` и `event` - команда и событие, обычно завязаны на path/queue/topic
* `T` - тип, над которым выполняется команда. Если не задан - считается уникальной в системе. Обычно типы статически заданы в приложении
* `args` - аргументы команды, DTO или примитивы.
* `value` - значение агрегата после выполнения команды.

Если переводить в HTTP+JSON `Create[List](name: String, description: String)`, получится:
```
POST /list
{
  "name": <string>
  "description": <string>
}
```
## List API (чистый CRUD)
* `Create[List](name: String, description: String) -> Created[List](id: UUID, name: String, description: String)`
* `Find[List](id: UUID) -> Found[List](id: UUID, name: String, description: String)`
* `Update[List](id: UUID, name: String, description: String) -> Updated[List](id: UUID, name: String, description: String)`
* `Delete[List](id: UUID) -> Deleted[List](id: UUID, name: String, description: String)`

## Item API
* `Create[Item](name: String, description: String) -> Created[Item](id: UUID, name: String, description: String)`
* `Find[Item](id: UUID) -> Found[Item](id: UUID, name: String, description: String)`
* `Update[Item](id: UUID, name: String, description: String) -> Updated[Item](id: UUID, name: String, description: String)`
* `Delete[Item](id: UUID) -> Deleted[Item](id: UUID, name: String, description: String)`
* SetAlarm(id: UUID, when: Timestamp) -> AlarmSet(item: Item, when: Timestamp)
* -> Alarm(item: Item) - будет передано по WS

## Errors
TODO