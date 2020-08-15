## CRUD
* Create(ID, Instance)
* Read(Get1(ID), GetAll)
* Update(ID, Instance)
* Delete(ID)

## +Query API
* Find(Query)

## +Batch
* CreateAll(Index[ID, Instance])
* DeleteAll()
* ReplaceAll(Index[ID, Instance]) (= DeleteAll + CreateAll)

We are here
*** 

## +Recons
* CompareToIncoming(Index[ID, Instance])
* CompareToExisting(Index[ID, Instance])

## +Validation
* Validate()

## +Versioning
* Move(oldID, newID, Instance) (Update ID)
* Split(?)
* Merge(?)
* Copy = Create(newID, Get(ID)
* Change (From, List[Create|Update|Delete|Move|Split|Merge|Copy])
* ChangeLog
* Tag
  * Version (Branch)
  * Label
