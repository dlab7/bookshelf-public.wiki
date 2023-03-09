
## BookShelf
- UserId
- BookId
- Comment
- Tags (RDB 에서 설계 어떻게 할지?)

## Book
- Title
- Author
- Publisher
- Cateogry
- PublishYear

(RDB 에만 있는 필드)
- CreateAt
- UpdatedAt



## Considerations
- Tag 어떻게 저장할지?
  1. comma seperator  with String
  2. Tag table.    bookId |  TagId   ,   TagId | Tag
  3. Array type?
  4. ...


