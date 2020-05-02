Пример простого приложения ToDo.

# Контракты
OAS https://github.com/rudiments-dev/hardcore/blob/%2325/todo-example-app/todo-example-app/todo.yaml 

# Модель
```
Item(
  id: UUID = Defaults.uuid,
  name: String,
  done: Boolean,
  comment: Option[String]
)
```

# Сообщения
* CRUD+Batch (стандартные для модуля) для Item
* Done(id: ID)
* AlreadyDone(item: Item)
* Undone(id: ID)
* AlreadyNotDone(item: Item)