# Название статьи
## Подзаголовок
### Заголовок

**жирный**

_курсив_

`код в одну линию`

```java
package pro.sky.java.course2;

public class Main {
    public static void main(String[] args) {
        Book[] books = new Book[]{
                new Book("Книга 1", "Автор 1"),
                new Book("Book 2", "Author 2"),
                new Book("Book 3", "Author 3"),
                new Book("Book 4", "Author 4")
        };
        for (int i = 0; i < books.length; i++) {
            System.out.println(books[i]);
        }
    }
}
```
- список
+ список
* список

1. нумерованный список
1. нумерованный список
1. нумерованный список
---
разделение
***
>цитата 

[название ссылки](https://github.com/53rus/Ticket11/wiki/Markdown-demo/_edit)

![Markdown](https://jtleek.com/modules/assets/img/toolBox/rmarkdown.png)

|Column1|Column2|Column3|
|---|---|---|
|123|456|789|
|qqq**eee**sa|qe _qw_ eq| eqwe 112|

- [x] выбор 
- [ ] не выбор
