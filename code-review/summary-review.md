# Сводный отчёт по код-ревью проекта `tennis-scoreboard`

# Review на реализацию от [@toanio](https://github.com/Toanio/tennis-scoreboard_by_Toanio) проекта [Табло теннисного матча](https://zhukovsd.github.io/java-backend-learning-course/projects/tennis-scoreboard/)

> Ревью выполнено в формате fork-а репозитория и добавления комментариев 'In-Situ' и обучающих заметок в формате markdown.

К классам и файлам конфигурации добавлены подробные комментарии. 

Там же есть ссылки на файлы, объясняющие некоторые особо значимые темы. 

Сами файлы с заметками находятся в одном пакете с классами, к которым относится тема заметки.

```
В `TODO`-комментариях️ описаны критически важные замечания, а также места нарушения ТЗ.
```

Список всех `TODO`-комментариев сгруппированных по пакетам и классам можно посмотреть в Idea через меню: `View` -> `Tool Windows` -> `TODO`

Читать стоит в таком порядке:

1. В файле `1-functional-overview.md` описан функциональный обзор приложения.

2. В файле `2-refactoring-roadmap.md` находится план работы над исправлениями.

- В файле `Common.md` описаны замечания, относящиеся ко всему проекту или нескольким его частям. (можно читать в любое время)

- В файле `Pluses.md` описаны наиболее значимые плюсы. (можно читать в любое время)

- В файле `Conclusion.md` находится заключение. (можно читать в любое время)

```text
Знаком ❗️ помечены критически важные замечания, а также места нарушения ТЗ.
```

## Функциональный обзор

- Сообщения об ошибке валидации имени сейчас отображаются по очереди:

![](images/Screenshot_01.png)

![](images/Screenshot_02.png)

![](images/Screenshot_03.png)

Это ухудшает пользовательский опыт. Лучше сразу отображать все сообщения, чтобы пользователь мог исправить всё разом.

- Сейчас нельзя создать игроков с буквой ё в имени:

![](images/Screenshot_04.png)

Стоит разрешить букву ё, пробелы, дефисы и апострофы.

- Сейчас можно создать игроков с такими именами:

![](images/Screenshot_05.png)

Раз в проекте есть валидация, стоит добавить проверку, что в имени есть буквы.

- ❗️Последний сыгранный матч отображается на непредсказуемой позиции в середине списке на странице завершённых матчей — чтобы посмотреть его результат в таблице надо внимательно просматривать много матчей. Лучше, чтобы последний завершённый отображался первым в списке (на первой странице).

![](images/Screenshot_06.png)

- ❗️Сейчас если в поисковом запросе есть пробелы, то возвращается ошибка 400.

![](images/Screenshot_07.png)

Лучше при любом поисковом запросе возвращать результат — список матчей или пустой список, а не ошибку.

---

## com.example.tennis.scoreboard.exception

### GlobalExceptionHandler

Вместо "магических чисел" лучше использовать константы HttpStatus или фабричные методы ResponseEntity.
```java
@ExceptionHandler(MethodArgumentTypeMismatchException.class)
public ResponseEntity<MessageDto> handleWrongUUID(MethodArgumentTypeMismatchException ex) {
    return ResponseEntity.status(400).body(new MessageDto("Invalid UUID"));
}
```
***

MethodArgumentTypeMismatchException возникает при неверном типе любого параметра (например, page=abc), а не только UUID. Жёстко зашитое сообщение "Invalid UUID" будет вводить в заблуждение. Лучше формировать сообщение динамически, используя имя параметра ex.getName().
```java
@ExceptionHandler(MethodArgumentTypeMismatchException.class)
public ResponseEntity<MessageDto> handleWrongUUID(MethodArgumentTypeMismatchException ex) {
    return ResponseEntity.status(400).body(new MessageDto("Invalid UUID"));
}
```
***

Обрабатывается MatchNotFoundException, а метод называется handlePlayerAlreadyExists. Обработчики для MatchNotFoundException и PlayerNotFoundException полностью дублируют друг друга. Их можно объединить в один метод так: @ExceptionHandler({MatchNotFoundException.class, PlayerNotFoundException.class}).
```java
@ExceptionHandler(MatchNotFoundException.class)
public ResponseEntity<MessageDto> handlePlayerAlreadyExists(MatchNotFoundException ex) {
    return ResponseEntity.status(404).body(new MessageDto(ex.getMessage()));
}
```
***

Метод error.getCode() может вернуть null и вызов .equals() приведёт к NullPointerException. Безопаснее вызывать "NotBlank".equals(error.getCode()). Список fieldErrors может оказаться пустым и тогда fieldErrors.get(0) упадёт с IndexOutOfBoundsException. Надёжнее использовать ex.getBindingResult().getAllErrors().stream().findFirst(). Ещё лучше — возвращать клиенту сразу весь список ошибок. Это улучшит пользовательский опыт.
```java
String errorMessage = fieldErrors.stream()
        .filter(error -> error.getCode().equals("NotBlank") || error.getCode().equals("NotNull"))
        .map(FieldError::getDefaultMessage)
        .findFirst()
        .orElseGet(() -> fieldErrors.get(0).getDefaultMessage());
```
***

Этот обработчик и handlePlayerNotEquals полностью идентичны. Их тоже можно объединить в один метод.
```java
@ExceptionHandler(PlayerAlreadyExistsException.class)
public ResponseEntity<MessageDto> handlePlayerAlreadyExists(PlayerAlreadyExistsException ex) {
    return ResponseEntity.status(409).body(new MessageDto(ex.getMessage()));
}
```
***

Вызов .iterator().next() без проверки на пустоту может привести к NoSuchElementException. Безопаснее использовать .stream().findFirst().map(ConstraintViolation::getMessage).orElse("Validation error"). И здесь тоже лучше возвращать клиенту сразу весь список ошибок. Это улучшит пользовательский опыт.
```java
String errorMessage = ex.getConstraintViolations()
        .iterator()
        .next()
        .getMessage();
```
***

Опечатка: handlePlayerNotEquals -> handlePlayersNotEquals.
```java
@ExceptionHandler(PlayersNotEqualsException.class)
public ResponseEntity<MessageDto> handlePlayerNotEquals(PlayersNotEqualsException ex) {
    return ResponseEntity.status(409).body(new MessageDto(ex.getMessage()));
}
```
***

### MatchNotFoundException

Шаблон сообщения для этого исключения можно хранить в виде константы в самом классе исключения, а в конструктор получать ID матча.
```java
public MatchNotFoundException(String message) {
    super(message);
}
```
***

### MessageDto

Точнее назвать ErrorDto
```java
public record MessageDto(
        String message
) {
}
```
***

### PlayerAlreadyExistsException

Шаблон сообщения для этого исключения можно хранить в виде константы в самом классе исключения, а в конструктор получать только имя игрока.
```java
public PlayerAlreadyExistsException(String message) {
    super(message);
}
```
***

### PlayerNotFoundException

Шаблон сообщения для этого исключения можно хранить в виде константы в самом классе исключения, а в конструктор получать только имя игрока.
```java
public PlayerNotFoundException(String message) {
    super(message);
}
```
***

### PlayersNotEqualsException

Сообщение для этого исключения можно хранить в виде константы в самом классе исключения.
```java
public PlayersNotEqualsException(String message) {
    super(message);
}
```
***

## com.example.tennis.scoreboard.match

### Архитектурный анти-паттерн: "Толстый контроллер" (Fat Controller)

"Толстый контроллер" — это распространенный анти-паттерн в приложениях, построенных на архитектуре MVC (Model-View-Controller). Он возникает, когда слой контроллеров берет на себя слишком много ответственности. Вместо того чтобы быть тонким связующим звеном, он разрастается и вбирает в себя логику, которая должна находиться в других слоях приложения.

#### Как должно быть

В идеальной архитектуре **"Худые контроллеры, толстые модели" (Thin Controllers, Fat Models)**, обязанности строго разделены:

| Слой  | Обязанности |
|:---|:---|
| **Худой Контроллер** (Thin Controller) | - Принять HTTP-запрос и разобрать его параметры.<br>- Вызвать **один** метод в сервисном слое (модели), передав ему эти данные.<br>- Получить от сервиса результат. <br>- Выбрать подходящее представление (View) и передать ему результат для отображения. |
| **Толстая Модель (Сервисный слой)** (Fat Model) | - Бизнес-логика: Сложные вычисления, принятие решений, изменение состояния бизнес-сущностей.<br>- Логика доступа к данным: Прямые запросы к базе данных (например, через DAO или EntityManager).<br>- Оркестрация: Координация работы нескольких сервисов для выполнения одной бизнес-операции.<br>- Управление транзакциями.|

При таком подходе бизнес-логика становится независимой от веб-слоя, легко тестируется и может быть переиспользована где угодно.

"Толстый контроллер" нарушает это разделение. Он начинает содержать в себе бизнес-логику, логику доступа к данным, оркестрацию нескольких сервисов и даже форматирование данных.

#### Последствия "Толстого контроллера"

1. Нарушение Принципа единственной ответственности (SRP): Контроллер начинает делать всё сразу, что делает код запутанным и сложным для понимания.

2. **Низкая тестируемость:** Бизнес-логику внутри контроллера практически невозможно протестировать в изоляции от веб-контекста.

3. **Плохая переиспользуемость:** Логика, "запертая" в контроллере, не может быть повторно использована в других частях системы (например, в фоновых задачах или для мобильного API).

4. **Дублирование кода (нарушение DRY):** Если похожая бизнес-операция понадобится в другом контроллере, высока вероятность, что разработчик просто скопирует кусок кода, вместо того чтобы вынести его в общий сервис.

5. **Сложность в поддержке:** Код становится запутанным, а его обязанности — размытыми, что усложняет отладку и внесение изменений.

#### Решение

Решение заключается в рефакторинге: необходимо переносить всю бизнес-логику и логику оркестрации из контроллеров в соответствующий **сервисный слой**. Контроллер должен оставаться "худым" — его единственная задача быть посредником между миром HTTP и приложением.

### Принцип наименьшего удивления (Principle of Least Astonishment, POLA)

**Система должна вести себя так, как от неё ожидает большинство пользователей (разработчиков), и не должна вызывать удивление или замешательство.**

Это означает, что API, класс, метод или даже однострочное выражение должны быть **интуитивно понятными** и **предсказуемыми** для другого разработчика.

### Ключевые аспекты принципа

- Следование общепринятым соглашениям и идиомам: Имена методов и классов должны точно отражать их поведение. Геттеры начинаются с `get`/`is`, сеттеры — с `set`. Классы — `CamelCase`, переменные — `camelCase`, константы — `UPPER_SNAKE_CASE`.

- Предсказуемость поведения: Поведение методов должно быть интуитивно понятным и соответствовать тому, что подразумевает их имя и сигнатура.

- Соблюдение контрактов методов:

  - Если метод называется `getSomething()`, он должен возвращать что-то, а не изменять состояние.

  - Если метод называется `calculateSomething(params)`, он должен вычислять и возвращать результат, а не изменять переданные параметры.

- Следование единому стилю: Если в одном методе используется порядок параметров `(source, destination)`, то его следует придерживаться во всех похожих методах. Нельзя в другом методе делать `(destination, source)`.

- Согласованные возвращаемые значения: Если семейство методов возвращает `-1` при ошибке, не стоит в одном из них возвращать `0` или бросать исключение без веской причины.

Принцип наименьшего удивления в программировании — это о снижении когнитивной нагрузки на других разработчиков. Это создание кода, который ведёт себя так, как от него ждут, потому что он следует установленным правилам, здравому смыслу и согласованности. Следование этому принципу напрямую ведёт к созданию более чистого, поддерживаемого и надёжного кода.

### Анемичная vs Богатая модель предметной области

**Богатая модель** инкапсулирует как данные (состояние), так и всю связанную с ними бизнес-логику и поведение внутри классов предметной области, обеспечивая высокий уровень инкапсуляции.

**Анемичная модель**, напротив, содержит только свойства (данные), а логика обработки этих данных вынесена в другие компоненты (как правило, сервисы).

**Богатая модель (Rich Domain Model / Fat Model):**
- Интегрирует данные и бизнес-логику в единое целое (в классах сущностей).
- Объекты являются полноценными и самодостаточными, отвечают за собственную консистентность и поведение.
- Соответствует ключевой идее объектно-ориентированного программирования — инкапсуляции.
- Основа Domain-Driven Design (DDD) и чистой архитектуры.

**Анемичная модель (Anemic Model):**
- Хранит только состояние (свойства/поля).
- Поведение (методы с бизнес-логикой) отсутствует или сведено к минимуму (сеттеры/геттеры).
- Классы больше напоминают структуры данных (DTO) или записи (record), а не полноценные объекты.
- Часто приводит к "Сервисному спагетти-коду" (Service Layer Spaghetti), когда сервисы разрастаются, управляя данными извне.

### Краткий чек-лист проверки успешного проектирования богатой доменной модели матча:
- Объект сам контролирует своё состояние и не позволяет перевести себя в невалидное состояние.
- Объектно-ориентированный дизайн: Данные и поведение, которое с ними работает, находятся вместе.
- Простота тестирования: Можно создать экземпляр матча и протестировать всю логику игры, вызывая для начисления очков всего один метод.
- Можно создать новый "уровень" теннисного матча с особыми правилами (например, гейм, где счёт идёт с шагом +8 очков) без изменения логики текущих классов. Суть этой проверки не в том, что в проекте понадобится такой необычный гейм, а в том, чтобы проверить и наглядно убедиться, насколько гибким и расширяемым получился дизайн.

### Использование зарезервированных слов в качестве названий в БД

Использование зарезервированного слова (например, `USER`, `ORDER`, `GROUP`) в качестве названия таблицы в базе данных — это плохая практика, которая может привести к ряду проблем.

Вот основные из них:

### 1. Синтаксические ошибки

Это самая главная и частая проблема. SQL-парсер видит зарезервированное слово и ожидает определённой синтаксической конструкции, а не названия таблицы.

**Пример:**
При попытке получить все записи из таблицы с названием `ORDER`.
```sql
SELECT * FROM ORDER;
```
этот запрос, скорее всего, вызовет ошибку, потому что `ORDER` — это ключевое слово для `ORDER BY` (сортировка). Парсер будет ожидать после него `BY` и не поймёт, что `ORDER` — это название таблицы.

### 2. Необходимость экранирования (Quoting)

Чтобы обойти синтаксические ошибки, придётся постоянно заключать название таблицы в специальные кавычки, которые зависят от конкретной СУБД:

* **MySQL / MariaDB:** обратные кавычки (`` ` ``)
    ```sql
    SELECT * FROM `ORDER`;
    ```
* **PostgreSQL / Стандарт SQL:** двойные кавычки (`" "`)
    ```sql
    SELECT * FROM "ORDER";
    ```
* **SQL Server:** квадратные скобки (`[ ]`)
    ```sql
    SELECT * FROM [ORDER];
    ```

### 3. Снижение читаемости и усложнение кода

Из-за необходимости постоянного экранирования код становится менее читаемым. Разработчики могут легко забыть поставить кавычки, что приведёт к ошибкам, на поиск которых уйдёт время.

### 4. Проблемы с ORM и другими инструментами

Инструменты, которые автоматически генерируют SQL-запросы (например, Hibernate, JPA, SQLAlchemy и другие ORM), а также различные GUI-клиенты и утилиты для миграции, могут не справиться с такими названиями. Они могут не знать, что `ORDER` нужно экранировать, и будут генерировать нерабочий SQL-код. Это потребует дополнительной конфигурации или ручного вмешательства.

### 5. Потеря переносимости

Ключевые слова могут отличаться в разных СУБД. Слово, которое не зарезервировано в одной системе, может быть зарезервировано в другой. Если команда сменит СУБД, проект с такими названиями таблиц потребует значительной доработки.

---

**Лучшая практика:**

**Никогда не использовать зарезервированные слова для названий таблиц, столбцов и других объектов в БД.**

Всегда проверять список зарезервированных слов для основных СУБД. Чтобы избежать случайных совпадений, можно придерживаться соглашений об именовании, например:
* Использовать префиксы: `tbl_order`.
* Использовать множественное число (если слово во множественном числе не зарезервировано): `orders` (слово `orders` не зарезервировано).
* Добавлять суффиксы: `order_data`.

### ActiveMatch

У некоторых полей отсутствует явный модификатор доступа — это ослабляет инкапсуляцию класса.
```java
private final ActivePlayer player1;
private final ActivePlayer player2;
```
***

Класс отвечает за обработку счёта на всех этапах игрового процесса в матче — это слишком большая ответственность для одного класса и нарушает SRP (Single Responsibility Principle). Лучшим решением в этом направлении было бы, чтобы за логику на каждом уровне (матч-сет-гейм) отвечал отдельный класс. Такой подход больше соответствовал бы ООП-стилю и принципу единственной ответственности для каждого класса. А также это упростило бы чтение и поддержку кода.
```java
public class ActiveMatch {
```
***

Класс позволяет любому внешнему коду в произвольный момент изменять своё состояние (например через методы reset*). Это является признаком анемичной модели. (см. файл "reach-anemic-model.md" в этом же пакете) Класс должен самостоятельно и полностью управлять своим состоянием, предоставляя наружу только необходимые методы, для запуска этих изменений.
```java
public class ActiveMatch {
```
***

Все "магические числа" лучше вынести в именованные константы.
```java
final int SET_TO_WIN = 2;
```
***

Составные условия из `if` требуют усилий для понимания. Сложные логические выражения ухудшают читаемость кода и увеличивают вероятность ошибки при их написании или изменении. Лучше вводить поясняющие переменные или выносить такие условия в отдельный `private`-метод с понятным названием, которое описывает бизнес-правило.
```java
private void scoreRegularGame(ActivePlayer player, ActivePlayer opponent) {
    if (checkDeuce(player, opponent)) {
```
***

Риск NPE: в методах startTieBreak и stopTieBreak зануляются обычные очки, когда начинается тай-брейк, и наоборот. При этом нигде в коде нет проверок на null (например, в checkDeuce или isWinningPoint).
```java
public void startTieBreak(ActivePlayer player, ActivePlayer opponent) {
    isTieBreak = true;
    player.setPoints(null);
    opponent.setPoints(null);
```
***

В MatchService есть прямое обращение к этому полю. Прямой доступ к полям класса нарушает инкапсуляцию и создаёт сильную связанность между классами: любой класс из того же пакета может не только прочитать это поле, но и случайно перезаписать его, сломав состояние матча. Поле должно быть private, а для безопасного чтения стоит предоставить геттер (или метод isFinished()).
```java
String winnerName = null;
boolean isTieBreak = false;
```
***

Константы объявляются первыми (пишутся в самом верху) в классе. У константы должен быть модификатор static.
```java
final int SET_TO_WIN = 2;
```
***

Модель матча должна создавать объекты счёты для игроков, а не принимать их в конструктор. Объекты ActivePlayer не имеют смысла сами по себе в отрыве от ActiveMatch, поэтому не должны создавать где-то вовне.
```java
public ActiveMatch(ActivePlayer player1, ActivePlayer player2) {
    this.player1 = player1;
    this.player2 = player2;
```
***

Нет проверки на то, что матч не завершён. Попытка начислить очко в уже завершённом матче — это не нормальная ситуация и должна приводить к исключению.
```java
public void addPoint(String playerName) {
    ActivePlayer player = findPlayer(playerName);
```
***

Вместо двух методов isOpponentAD и isPlayerAD достаточно было бы иметь один hasAdvantage(ActivePlayer player).
```java
private boolean isOpponentAD(ActivePlayer opponent) {
    return opponent.getPoints() == Points.AD;
}
```
***

Метод не выполняет поиск, потому лучше назвать его get*
```java
private ActivePlayer findPlayer(String playerName) {
```
***

Исключение "игрок не найден" не подходит для метода, который не выполняет поиск. Неправильные исключения вводят в заблуждение и усложняют отладку кода.
```java
throw new PlayerNotFoundException("Player " + playerName + " not found");
```
***

### ActivePlayer

Класс является анемичной моделью — он является лишь контейнером для данных, а значительная часть логики находится в другом классе. Если бы у класса были методы, совершающие необходимую работу над полями, это больше соответствовало бы ООП стилю и обязанности класса (в роли доменной модели). Также, эту часть логики было бы легче тестировать. (см. файл "reach-anemic-model.md" в этом же пакете)
```java
public class ActivePlayer {
```
***

Сейчас класс позволяет внешнему коду привести объект в некорректное состояние. Например, установить одновременно счёт для тай-брейка и гейма, а также в любой момент времени сбросить очки. Класс модели должен защищать свои инварианты и не позволять создание объекта в состоянии, не соответствующем правилам модели.
```java
public class ActivePlayer {
```
***

Класс отвечает за хранение очков на всех этапах игрового процесса в матче — это слишком большая ответственность для одного класса и нарушает SRP (Single Responsibility Principle). Лучшим решением в этом направлении было бы, чтобы за счёт на каждом уровне (матч-сет-гейм) отвечал отдельный класс. Такой подход больше соответствовал бы ООП-стилю и принципу единственной ответственности для каждого класса.
```java
public class ActivePlayer {
```
***

Поля games и sets не могут быть null — для них лучше использовать примитивный тип int вместо обёртки Integer.
```java
private Integer games = 0;
private Integer sets = 0;
```
***

Конструктор без агрументов позволяет создать игрока без имени. Класс модели должен защищать свои инварианты и не позволять создание объекта в состоянии, не соответствующем правилам модели.
```java
public ActivePlayer() {
}
```
***

Метод нарушает Принцип наименьшего удивления (см. файл "pola.md" в этом же пакете) Названия с префиксом set принято использовать для установки значения, принимаемого в аргументы метода.
```java
public void setPoints() {
    this.points = switch (points) {
```
***

В логике установки следующего значения для points после AD нет значения. Поэтому вместо "тихого" перехода AD -> Points.ZERO здесь лучше выбрасывать исключение, а логику перехода к счёту в новом гейме обрабатывать в другом месте.
```java
case AD -> Points.ZERO;
```
***

### ActivePlayerMapper

Для "spring" в mapstruct есть специальная константа: MappingConstants.ComponentModel.SPRING
```java
@Mapper(componentModel = "spring")
```
***

Раз для преобразования из модели в DTO создан отдельный компонент — маппер, было бы более уместным, чтобы именно он знал о том, как отображается счёт в гейме, а не класс модели счёта.
```java
@Mapping(target = "points", expression = "java(player.getPoints().getDisplayValue())")
ActivePlayerDTO mapToDto(ActivePlayer player);
```
***

### Match

"matches" является зарезервированным словом в некоторых СУБД. Здесь проблем не будет, но лучше не выбирать такие названия. (см. файл "sql-keywords.md" в этом же пакете)
```java
@Table(name = "matches")
```
***

У полей отсутствует явный модификатор доступа — это ослабляет инкапсуляцию класса.
```java
Integer id;
```
***

Стоит добавить проверки, что игроки разные и победитель один из игроков. Например, через аннотацию org.hibernate.annotations.Check над классом.
```java
public class Match {
```
***

Связи `@ManyToOne` не имеют явного указания о стратегии загрузки. По умолчанию для `@ManyToOne` используется `FetchType.EAGER`, что приводит к немедленной загрузке связанных сущностей при загрузке `Match`. Это может вызывать проблемы производительности (N+1 запросов) и излишнюю загрузку данных, особенно если связанные объекты не всегда нужны.
```java
@ManyToOne
@JoinColumn(name = "player1")
Player player1;
```
***

сеттеры не нужны — позволяют создать объект с установленным id или изменить состав игроков после создания (например сделать постороннего игрока победителем).
```java
public void setPlayer1(Player player1) {
    this.player1 = player1;
}
```
***

Для обязательных полей стоит добавить `optional = false` в `@ManyToOne` или `nullable = false` в `@JoinColumn` (можно добавить оба параметра). Целостность данных должна обеспечиваться на всех уровнях: в приложении (валидация) и в БД (constraints). Отсутствие ограничений в БД означает, что данные могут быть испорчены из-за ошибок в приложении или при прямом доступе к БД.
```java
@ManyToOne
@JoinColumn(name = "player1")
Player player1;
```
***

Колонки игроков и победителя в `@JoinColumn` названы `player1`, `player2`, `winner`. Для колонок, хранящих внешний ключ, уместно добавлять суффикс `_id`, чтобы было очевидно, что в них хранится идентификатор, а не какая-то другая информация.
```java
@JoinColumn(name = "player1")
Player player1;
```
***

Спецификация JPA требует наличия конструктора без аргументов для создания экземпляров сущностей, однако ему не обязательно быть `public`. Когда конструктор публичный, он становится частью общедоступного API класса. Это позволяет использовать его для создания "пустых", невалидных объектов (без установки обязательных полей) в любом месте приложения, хотя он предназначен исключительно для внутреннего использования фреймворком (JPA). Хорошим подходом будет ограничить область видимости этого конструктора до `protected`. Это делает его недоступным для прямого вызова из других пакетов, но оставляет видимым для JPA и дочерних классов.
```java
public Match() {
}
```
***

ID в этом проекте генерируется и устанавливается в Entity фреймворком, а конструктор с ID позволяет создать объект с установленным id из приложения.
```java
public Match(Integer id, Player player1, Player player2, Player winner) {
    this.id = id;
    this.player1 = player1;
    this.player2 = player2;
    this.winner = winner;
}
```
***

### MatchController

Вместо "магических чисел" 201, 200 стоит использовать константы HttpStatus или фабричные методы ResponseEntity.ok() и ResponseEntity.created().
```java
return ResponseEntity.status(201).body(new MatchDTOResponse(matchService.createMatch(request)));
```
***

Контроллер не должен заниматься сборкой DTO для ответа — это ответственность сервисного слоя или маппера. Лучше, чтобы matchService.createMatch(request) сразу возвращал готовый DTO-ответ. (см. файл "fat-controller.md" в этом же пакете) Вызовы методов builder-а удобнее читать, если они расположены на отдельных строках: ResponseEntity.status(201).body(new MatchDTOResponse(matchService.createMatch(request))); Код с промежуточными переменными с понятными именами читается лучше, чем вызовы методов, передаваемые в аргументы другим методам.
```java
return ResponseEntity.status(201).body(new MatchDTOResponse(matchService.createMatch(request)));
```
***

Имя метода лучше согласовать с бизнес-действием: addPoint вместо setPoint.
```java
public ResponseEntity<MatchInfoDTO> setPoint(
        @PathVariable UUID uuid,
        @RequestBody @Valid PlayersDTORequest request
)
```
***

Вызовы методов builder-а удобнее читать, если они расположены на отдельных строках: ResponseEntity.status(200).body(matchService.setPoint(uuid, request.name())); Код с промежуточными переменными с понятными именами читается лучше, чем вызовы методов, передаваемые в аргументы другим методам.
```java
return ResponseEntity.status(200).body(matchService.setPoint(uuid, request.name()));
```
***

На параметре Pageable не указана аннотация @SortDefault (или @PageableDefault(sort = ...)). И в запросе в репозитории тоже отсутствует ORDER BY. Если клиент не передаст параметр sort в URL, Spring инициализирует Pageable со значением Sort.unsorted() и порядок записей будет недетерминированным. При переходе на вторую страницу пользователь может увидеть дубликаты матчей с первой страницы или пропустить некоторые записи.
```java
Pageable pageable
```
***

Вызовы методов builder-а удобнее читать, если они расположены на отдельных строках: ResponseEntity.status(200).body(matchService.allFinishMatches(playerName, pageable)); Код с промежуточными переменными с понятными именами читается лучше, чем вызовы методов, передаваемые в аргументы другим методам.
```java
return ResponseEntity.status(200).body(matchService.allFinishMatches(playerName, pageable));
```
***

Вызовы методов builder-а удобнее читать, если они расположены на отдельных строках: ResponseEntity.status(200).body(matchService.getMatchScore(uuid)); Код с промежуточными переменными с понятными именами читается лучше, чем вызовы методов, передаваемые в аргументы другим методам.
```java
return ResponseEntity.status(200).body(matchService.getMatchScore(uuid));
```
***

### MatchMapper

Для "spring" в mapstruct есть специальная константа: MappingConstants.ComponentModel.SPRING
```java
@Mapper(componentModel = "spring", uses = ActivePlayerMapper.class)
```
***

Можно разделить на FinishedMatchMapper и ActiveMatchMapper.
```java
public interface MatchMapper {
```
***

Можно просто mapToDto
```java
MatchInfoDTO mapToMatchInfoDto(ActiveMatch activeMatch);
```
***

Можно просто mapToDto
```java
FinishedMatchDTO mapToFinishMatchDto(Match match);
```
***

Можно mapToListDto
```java
List<FinishedMatchDTO> mapToFinishList (Page<Match> matches);
```
***

Можно mapToPageDto
```java
default MatchesDTO mapToMatchesDto(Page<Match> matches) {
```
***

Стоит удалять закомментированный код перед тем, как выполнять коммит
```java
//List<MatchesDTO> mapToMatchesDto(List<FinishedMatchDTO> matches);
```
***

### MatchRepository

ID в Match имеет тип Integer, а не Long, поэтому стоит типизировать интерфейс так: JpaRepository<Match, Integer>.
```java
public interface MatchRepository extends JpaRepository<Match, Long> {
```
***

Для выполнения регистронезависимого поиска по шаблону в PostgreSQL можно использовать оператор ILIKE.
```java
@Query("""
        SELECT m FROM Match m
        WHERE LOWER(m.player1.name) = LOWER(:playerName )
        OR LOWER(m.player2.name) = LOWER(:playerName)
        """)
```
***

Проблема N+1 в запросе выборки матчей. Метод выборки списка матчей выполняет HQL-запрос вида "SELECT m FROM Match m ...". Сущность `Match` имеет связи `@ManyToOne` с `Player`, поэтому при выполнении такого запроса Hibernate сначала получит список матчей (1 запрос), а затем он будет выполнять по 2 дополнительных `SELECT` запроса для каждого матча, чтобы получить связанных с ним игроков. Если на странице 10 матчей, это приведёт к 21 запросу (если все игроки будут разные) вместо одного.
```java
@Query("""
        SELECT m FROM Match m
        WHERE LOWER(m.player1.name) = LOWER(:playerName )
        OR LOWER(m.player2.name) = LOWER(:playerName)
        """)
```
***

Точнее было бы назвать findAllByPlayerNameIgnoreCase
```java
Page<Match> findByPlayerName(@Param("playerName") String playerName, Pageable pageable);
```
***

### MatchService

Класс совмещает несколько разных ответственностей: работает с текущими матчами, работает с завершёнными матчами, управляет хранилищем активных матчей в памяти. Это нарушает принцип единой ответственности (SRP). Стоит разделить эти роли на несколько более специализированных классов.
```java
public class MatchService {
```
***

Стоит использовать классы через их интерфейсы — Map<UUID, ActiveMatch> matchSession = new ConcurrentHashMap<>(); Map с матчами лучше назвать во множественном числе. У слова сессия есть конкретные значения в контексте бэкенда, поэтому для хранилища матчей стоит подобрать более подходящее название.
```java
private final ConcurrentHashMap<UUID, ActiveMatch> matchSession = new ConcurrentHashMap<>();
```
***

Проверка на совпадение имён должна учитывать регистр (equalsIgnoreCase), иначе можно создать матч между "Петя" и "петя", хотя в репозитории поиск игроков регистронезависимый.
```java
if (firstName.equals(secondName)) {
```
***

Название исключения PlayersNotEqualsException противоречит его смыслу — оно выбрасывается, когда игроки как раз совпадают. Неправильные исключения вводят в заблуждение и усложняют отладку кода. Лучше переименовать например в DuplicatePlayerException.
```java
throw new PlayersNotEqualsException("Players name cannot be equals");
```
***

Здесь используются сырые строки из request, хотя в начале метода пробелы уже были обрезаны в firstName и secondName. Нужно передавать уже очищенные переменные, иначе пробелы по краям помешают найти игрока.
```java
Player player1 = playerService.findPlayerByName(request.firstPlayerName());
Player player2 = playerService.findPlayerByName(request.secondPlayerName());
```
***

Лучше matchId
```java
UUID uuid = UUID.randomUUID();
```
***

Объекты моделей, которые используются в классах других моделей, должны создаваться внутри самого слоя моделей, а не в сервисе.
```java
ActivePlayer activePlayer1 = new ActivePlayer(player1.getName());
ActivePlayer activePlayer2 = new ActivePlayer(player2.getName());
```
***

Имя метода setPoint вводит в заблуждение — префикс `set` обычно используется для сеттеров, а здесь происходит начисление очка и обновление состояния матча. Лучше назвать addPoint.
```java
public MatchInfoDTO setPoint(UUID uuid, String name) {
```
***

Пропущен пробел перед "not found" — имя игрока склеится со следующим текстом.
```java
throw new PlayerNotFoundException("Player " + name + "not found");
```
***

Использование ConcurrentHashMap защищает только саму хэш-таблицу, но не состояние объекта ActiveMatch внутри неё. При одновременных запросах на начисление очка может возникнуть состояние гонки (race condition). Например, очки посчитаются некорректно или матч сохранится в БД дважды. Стоит сделать так, чтобы одновременно только один поток мог работать с конкретным объектом ActiveMatch.
```java
match.addPoint(player.getName());
```
***

Аннотация @Transactional здесь не работает, так как метод вызывается напрямую из другого метода этого же класса (self-invocation).
```java
@Transactional
public void saveFinishMatch(UUID uuid) {
```
***

Прямое обращение к полю match.winnerName нарушает инкапсуляцию — стоит создать и использовать match.isFinished().
```java
if (match.winnerName != null) {
```
***

Избыточный запрос для получения победителя — его можно вычислить из игроков.
```java
Player winner = playerService.findPlayerByName(match.winnerName);
```
***

В Java методы должны начинаться с глагола. Лучше getFinishedMatches или findAllFinishedMatches.
```java
public MatchesDTO allFinishMatches(String playerName, Pageable pageable) {
```
***

Возможно так будет читаться лучше: Page<Match> matches = playerName == null ? matchRepository.findAll(pageable) : matchRepository.findByPlayerName(playerName, pageable); return matchMapper.mapToMatchesDto(matches);
```java
if (playerName != null) {
    matches = matchRepository.findByPlayerName(playerName, pageable);
    return matchMapper.mapToMatchesDto(matches);
}
matches = matchRepository.findAll(pageable);
return matchMapper.mapToMatchesDto(matches);
```
***

Метод "получить счёт матча" возвращает "информацию о матче". Стоит переименовать DTO.
```java
public MatchInfoDTO getMatchScore(UUID uuid) {
```
***

Из сообщения в исключении не понятно, с каким именно ID не найден матч.
```java
throw new MatchNotFoundException("Match with this UUID not found");
```
***

### Points

Можно использовать полное имя ADVANTAGE
```java
AD("AD");
```
***

Доменная модель не должна знать то, как она отображается во View — это нарушает Принцип единой ответственности (SRP). В идеале эта логика должна быть в маппере.
```java
public String getDisplayValue() {
    return displayValue;
}
```
***

### ActivePlayerDTO

Класс хранит данные не только об игроке, но и о его счёте, поэтому больше подошло бы название, например, PlayerScoreDto.
```java
public record ActivePlayerDTO(
```
***

Поля games и sets не могут быть null, поэтому для них лучше использовать примитивный тип int вместо обёртки.
```java
Integer games,
Integer sets,
```
***

### MatchDTORequest

Суффикс Request уже подразумевает, что это объект передачи данных (DTO) для входящего запроса, поэтому использовать оба слова вместе избыточно.
```java
public record MatchDTORequest(
```
***

В аннотации @Size можно использовать плейсхолдеры в фигурных скобках: "Name must be between {min} and {max} characters", тогда соответствующие значения подставятся автоматически.
```java
@Size(min = 2, max = 30, message = "Name must be between 2 and 30 characters")
```
***

Можно назвать CreateMatchRequest.
```java
public record MatchDTORequest(
```
***

Сообщения можно сделать точнее: "First player name ..."
```java
@Size(min = 2, max = 30, message = "Name must be between 2 and 30 characters")
```
***

### MatchDTOResponse

Суффикс Response уже подразумевает, что это объект передачи данных (DTO) для ответа, поэтому использовать оба слова вместе избыточно.
```java
public record MatchDTOResponse(
```
***

### MatchesDTO

Поля currentPage и totalPages не могут быть null, поэтому для них лучше использовать примитивный тип int вместо обёртки.
```java
Integer currentPage,
Integer totalPages
```
***

Можно назвать точнее — например, MatchesPageDto.
```java
public record MatchesDTO(
```
***

## com.example.tennis.scoreboard.player

### Player

Нет индекса по имени для БД (должен быть по ТЗ). Его можно задать или через @Column(unique = true) или через аннотацию над классом. Можно задать индекс через аннотацию, чтобы у него было понятное имя — @Table(name = "players", indexes = @Index(...))
```java
@Table(name = "players")
```
***

У полей отсутствует явный модификатор доступа — это ослабляет инкапсуляцию класса.
```java
Integer id;
```
***

сеттеры не нужны — позволяют создать объект с установленным id или изменить имя игрока после создания.
```java
public void setName(String name) {
```
***

Стоит добавить nullable = false и length = 30
```java
@Column(name = "name")
```
***

Спецификация JPA требует наличия конструктора без аргументов для создания экземпляров сущностей, однако ему не обязательно быть `public`. Когда конструктор публичный, он становится частью общедоступного API класса. Это позволяет использовать его для создания "пустых", невалидных объектов (без установки обязательных полей) в любом месте приложения, хотя он предназначен исключительно для внутреннего использования фреймворком (JPA). Хорошим подходом будет ограничить область видимости этого конструктора до `protected`. Это делает его недоступным для прямого вызова из других пакетов, но оставляет видимым для JPA и дочерних классов.
```java
public Player() {
}
```
***

ID в этом проекте генерируется и устанавливается в Entity фреймворком, а конструктор с ID позволяет создать объект с установленным id из приложения.
```java
public Player(Integer id, String name) {
```
***

сеттер для имени не нужен — имя игрока уникально и неизменно в этом проекте, а сеттер позволяет изменить имя игрока после создания.
```java
public void setName(String name) {
```
***

### PlayerController

Эндпоинты этого контроллера не предусмотрены ТЗ. Но если они созданы, то было бы уместно сделать для них страницу на фронтенде.
```java
public class PlayerController {
```
***

Эндпоинт создания игрока должен возвращать данные созданной сущности, а сообщение о создании.
```java
public ResponseEntity<MessageDto> createPlayers(
```
***

Вместо магического числа 201 можно использовать ResponseEntity.created() или ResponseEntity.status(HttpStatus.CREATED). Вызовы методов builder-а удобнее читать, если они расположены на отдельных строках...
```java
return ResponseEntity.status(201).body(service.createPlayer(request));
```
***

В названии больше подошёл бы глагол get или find вместо show.
```java
public List<PlayersDTO> showAllPlayers(
```
***

На параметре Pageable не указана аннотация @SortDefault (или @PageableDefault(sort = ...)). Если клиент не передаст параметр sort в URL, Spring инициализирует Pageable со значением Sort.unsorted() и порядок записей будет недетерминированным. При переходе на вторую страницу пользователь может увидеть дубликаты матчей с первой страницы или пропустить некоторые записи.
```java
Pageable pageable
```
***

### PlayerMapper

Для "spring" в mapstruct есть специальная константа: MappingConstants.ComponentModel.SPRING
```java
@Mapper(componentModel = "spring")
```
***

Можно назвать mapToListDto
```java
List<PlayersDTO> mapToDto(Page<Player> players);
```
***

### PlayerRepository

ID в Player имеет тип Integer, а не Long, поэтому стоит типизировать интерфейс так: JpaRepository<Player, Integer>.
```java
public interface PlayerRepository extends JpaRepository<Player, Long> {
```
***

Лучше возвращать Optional<Player>, чтобы метод никогда не возвращал null.
```java
Player findByNameIgnoreCase(String name);
```
***

### PlayerService

Метод создания игрока должен возвращать данные созданной сущности, а сообщение о создании.
```java
public MessageDto createPlayer(PlayersDTORequest request) {
```
***

Ошибкой является не наличие игрока в БД, а нарушение уникальности имени.
```java
throw new PlayerAlreadyExistsException("Players already exist");
```
***

Код с промежуточными переменными с понятными именами читается лучше, чем вызовы методов, передаваемые в аргументы другим методам.
```java
playerRepository.save(new Player(request.name()));
```
***

Метод сервиса после успешного создания игрока не должен возвращать MessageDto из пакета exception.
```java
return new MessageDto("Player successfully created");
```
***

В названии больше подошёл бы глагол get или find вместо show.
```java
public List<PlayersDTO> showAllPlayers(Pageable pageable) {
```
***

Непоследовательное использование @Transactional: над методом получения списка игроков есть @Transactional(readOnly = true), а над методом получения одного игрока — нет. Вслед за методом репозитория, этот метод может вернуть null. Лучше возвращать Optional<Player>. А также в идеале из сервиса возвращать DTO, а не JPA Entity.
```java
public Player findPlayerByName(String name) {
    return playerRepository.findByNameIgnoreCase(name);
}
```
***

### PlayersDTO

Если в DTO передаются данные одного игрока, то в названии стоит использовать единственное число: Player*.
```java
public record PlayersDTO(
```
***

### PlayersDTORequest

Суффикс Request уже подразумевает, что это объект передачи данных (DTO) для входящего запроса, поэтому использовать оба слова вместе избыточно.
```java
public record PlayersDTORequest(
```
***

Если в теле запроса передаются данные одного игрока, то в названии стоит использовать единственное число: Player*.
```java
public record PlayersDTORequest(
```
***

Можно назвать CreatePlayerRequest.
```java
public record PlayersDTORequest(
```
***

Реальные имена могут содержать дефисы, точки и апострофы. А также было бы уместно разрешить букву ё. А также можно запретить цифры.
```java
@Pattern(regexp = "^[a-zA-Zа-яА-Я0-9]+$", message = "Name must not contain special characters")
```
***

В аннотации @Size можно использовать плейсхолдеры в фигурных скобках: "Name must be between {min} and {max} characters", тогда соответствующие значения подставятся автоматически.
```java
@Size(min = 2, max = 30, message = "Name must be between 2 and 30 characters")
```
***

Для сообщения к такому строгому паттеру больше подошло бы описание того, что МОЖНО использовать в имени.
```java
@Pattern(regexp = "^[a-zA-Zа-яА-Я0-9]+$", message = "Name must not contain special characters")
```
***

## Тесты

### ActiveMatchTest

Есть полезная аннотация org.junit.jupiter.api.BeforeEach. Метод с ней поможет избавиться от множественного дублирования в классе.
```java
public class ActiveMatchTest {
```
***

После рефакторинга слоя моделей стоит продумать для каждого нового класса детальные тесты, покрывающие основные, крайние и негативные кейсы.
```java
public class ActiveMatchTest {
```
***

Стоит давать тестам говорящие названия, из которых понятно, какое поведение и при каких условиях проверяется. Например, shouldIncrementPointsWhenPlayerScores вместо checkWinPoints, или использовать @DisplayName. Особенно это касается имён вроде checkAD и checkAD2.
```java
public void checkWinPoints() {
```
***

Также для лучшей читаемости стоит разделять тело теста пустыми строками на три логических блока (Arrange — Act — Assert) и использовать static import для методов Assertions.
```java
public void checkWinPoints() {
```
***

Полю не хватает модификатора private.
```java
ActiveMatch match;
```
***

Маппер не нужен в тестах класса модели.
```java
ActivePlayerMapper mapper;
```
***

Неинформативное название теста с цифрой в конце.
```java
public void checkAD2() {
```
***

```text
Знаком ❗️ помечены критически важные замечания, а также места нарушения ТЗ.
```

## В целом по проекту

- ❗️По ТЗ в проекте не должен использоваться Spring Boot

- Но если проект использует Spring Boot, то для его запуска не нужен внешний Tomcat (он подтягивается транзитивно через стартер `spring-boot-starter-web`). 

Чтобы привести конфигурацию к стандартному Spring Boot приложению надо:

  - Удалить зависимость `org.springframework.boot:spring-boot-starter-tomcat` с областью видимости `provided` из pom.xml. 
  - Spring Boot проект по умолчанию собирается в JAR, поэтому также стоит удалить строку `<packaging>war</packaging>` в pom.xml. 
  - В главном классе приложения (TennisScoreboardApplication) убрать наследование от SpringBootServletInitializer и переопределение метода `configure`.

- Местами в классах не хватает форматирования. Перед `git commit` можно нажимать (`cmd + alt + l` в Idea на mac os). Это работает как для текущего класса, так и для всего пакета: если выделить пакет и нажать комбинацию клавиш, то исправление форматирования будет выполнено для всех классов в этом пакете.

- Где-то числительные, обозначающие игроков, написаны цифрами (player1, player2), а где-то словами (firstPlayer, secondPlayer) — лучше выбрать один подход и во всём приложении использовать его.

  Отсутствие единого, последовательного стиля именования может затруднять чтение кода. Разработчику приходится тратить дополнительное время и умственные усилия, чтобы убедиться, что `player1` и `firstPlayer` являются обозначениями одной и той же сущности. Это создаёт ненужную когнитивную нагрузку.

  Также непоследовательное именование повышает риск случайных ошибок, особенно при копировании/вставке кода или при работе с большим количеством схожих переменных, когда легко перепутать один стиль с другим.

  Стоит привести именование к единому стилю, используя либо только цифры, либо только слова.

  Использование слов (например, `firstPlayer` и `secondPlayer`) даёт несколько преимуществ перед использованием цифр:
  - Визуальное различие и читаемость: Имена `firstPlayer` и `secondPlayer` визуально отличаются друг от друга сильнее, чем `player1` и `player2`. Это снижает вероятность их перепутать при быстром просмотре кода. Кроме того, такие имена читаются более естественно, как обычный текст.
  - Скорость работы в IDE: При вводе `first...`, IntelliJ IDEA однозначно предложит подсказку `firstPlayer`. При вводе `player...` IDE предложит оба варианта (`player1`, `player2`), что требует дополнительного действия для выбора нужного.
  - Удобство поиска: Искать по кодовой базе переменную тоже `firstPlayer` может быть проще, чем `player1` (по причине, из предыдущего пункта).

- ❗️Учётные данные из application.properties не должны попадать в github. Можно коммитить шаблон файла (application.properties.example), который будет содержать только названия всех необходимых переменных, но без их реальных значений.

- ❗️Сейчас HTML страницы находятся в `src/main/resources/static` и любая страница доступна по прямому URL.

Например, сейчас можно открыть http://157.66.101.203:8080/match-score.html и увидеть пустую страницу, предназначенную для текущего матча, котора должна быть доступна только при определённых условиях (когда матч создан).

![](images/Screenshot_08.png)

Стоит найти способ это исправить.

## Плюсы

- Имена классов, методов и переменных в целом понятны и отражают их назначение
- Есть разделение на слои (Controller -> Service -> Repository)
- Используются транзакции
- Управление транзакциями не находится в слое репозиториев
- Реализованы специализированные классы исключений
- Используется ConcurrentHashMap для хранения текущих матчей
- Корректная реализация основной бизнес-логики
- Логика обработки счёта не находится в сервисном слое
- Есть тесты для бизнес-логики
- Реализована валидация
- Реализованы мапперы
- Используется MapStruct
- Есть централизованная обработка исключений
- Используются DTO
- Работает фильтрация матчей по имени игрока
- Успешный деплой приложения
- Хороший стиль именования коммитов

## Заключение

Проект находится на нормальной для учебного приложения стадии первой реализации.

Есть много удачных решений и хороших подходов. Вместе с этим сохраняется значительный учебный потенциал.

Рефакторинг по описанным замечаниям выведет проект на качественно новый уровень и будет способствовать дополнительному развитию навыков разработки.
