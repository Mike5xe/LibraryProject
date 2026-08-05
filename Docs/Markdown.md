`### Описание.

1. Сущности:
    - Storage
    - Book
    - SortContainer
        - Author
        - Genre
        - PagesCount
        - ReaderScores
        - Popularity
        - Tags
    - Billing
    - ReaderTicket
        - PersonalData
        - ReaderStorage
        - ReaderGrade
    - SearchSystem


2. Первый этап.
    - Создаём сущность "Book"
    - Создаем сущность "Storage"
    - Создаём сущность "SortContainer" и наполняем.
    - Book должны иметь связь со всем списком в SortContainer
    - Storage имеет связь только с "Genre"
    - Book должны храниться в Storage в соответствии с Genre


3. Второй этап
    - Создаём ReaderTicket
    - Добавляем в ReaderTicket ReaderStorage, TicketGrade, PersonalData
    - Добавляем возможность перемещать книги из Storage в ReaderStorage конкретного ReaderTicket


4. Третий этап
    - Создаём Billing
    - Добавляем в биллинг таймер отсчёта и ограничение на количество Book в одном ReaderStorage
    - Все Book теперь должны идти в Storage через Billing и через него же возвращаться
    - Billing должен оповещать ReaderTicket о том что книгу пора возвращать и уведомлять о лимите по одновременно взятым Book
    - С момента передачи Book в ReaderTicket, Billing ведёт отсчёт (заранее заданный) до момента возврата.


5. Четвертый этап
    - Добавляем Search 
    - ReaderTicket через Search может поискать книги в наличии в Storage
    - Добавляем в Search SortContainer как фильтр для поиска книг


6. Пятый этап
    - Добавляем Queue
    - Через Search, ReaderTicket уже может искать книги, но взять или забронировать её он может только через Queue

7. Шестой этап
    - Добавляем в Billing условия повышения и понижения ReaderGrade
    - Внедряем автоматическое и ручное назначение ReaderGrade для ReaderTicket
    - Добавляем в Billing назначение оценок от ReaderTicket для Book с определённого ReaderGrade

Дополнить.

Я в общем-то тут.