# Лабораторна робота №6. Робота з СУБД MongoDB та реалізація операцій

- **Студент:** [ПІБ]
- **Група:** [Номер групи]
- **Середовище:** Windows 11, MongoDB Community Edition, mongosh 2.14.4, служба MongoDB (Running)
- **База даних:** library (books, authors, users)
- **Виконаний обсяг:** Рівень 1 (покроково виконано в mongosh)

## 1. Мета роботи
Освоїти принципи роботи з документоорієнтованою NoSQL СУБД MongoDB, навчитися виконувати базові операції створення, читання, оновлення та видалення документів, перевірити механізми індексації та порівняння продуктивності запитів з індексами й без них, а також сформувати відповіді на контрольні запитання.

## 2. Хід виконання

### 2.1. Перевірка середовища та підключення
Get-Service -Name "*Mongo*"
mongosh --version
mongosh

### 2.2. Створення бази даних і колекцій
use library;

db.createCollection("books", {
  validator: {
    $jsonSchema: {
      bsonType: "object",
      required: ["title", "author", "publication_year", "available"],
      properties: {
        title: { bsonType: "string" },
        author: { bsonType: "string" },
        publication_year: { bsonType: "int", minimum: 1000 },
        pages: { bsonType: "int", minimum: 1 },
        genres: { bsonType: "array", items: { bsonType: "string" } },
        available: { bsonType: "bool" }
      }
    }
  }
});

db.createCollection("authors");
db.createCollection("users");
show collections;

![Створення БД та колекцій](./screenshots/01_db_collections.png)

### 2.3. Наповнення колекцій (по 10 документів у кожну)
Використано різні структури даних: вкладені об'єкти, масиви та типізовані поля (Int32) для сумісності з JSON Schema.

db.authors.insertMany([
  { name: "Тарас Шевченко", birth_year: 1814, death_year: 1861, nationality: "український", tags: ["класик", "поезія"], meta: { era: "XIX" } },
  { name: "Леся Українка", birth_year: 1871, death_year: 1913, nationality: "український", tags: ["драма", "модернізм"], meta: { era: "XIX-XX" } },
  { name: "Іван Франко", birth_year: 1856, death_year: 1916, nationality: "український", tags: ["проза", "публіцистика"], meta: { era: "XIX-XX" } },
  { name: "Михайло Коцюбинський", birth_year: 1864, death_year: 1913, nationality: "український", tags: ["імпресіонізм"], meta: { era: "XIX-XX" } },
  { name: "Панас Мирний", birth_year: 1849, death_year: 1920, nationality: "український", tags: ["реалізм"], meta: { era: "XIX-XX" } },
  { name: "Григорій Квітка-Основ'яненко", birth_year: 1778, death_year: 1843, nationality: "український", tags: ["проза", "сатира"], meta: { era: "XVIII-XIX" } },
  { name: "Василь Стефаник", birth_year: 1871, death_year: 1936, nationality: "український", tags: ["новела"], meta: { era: "XX" } },
  { name: "Ольга Кобилянська", birth_year: 1863, death_year: 1942, nationality: "український", tags: ["модернізм"], meta: { era: "XIX-XX" } },
  { name: "Іван Нечуй-Левицький", birth_year: 1838, death_year: 1918, nationality: "український", tags: ["побут", "реалізм"], meta: { era: "XIX-XX" } },
  { name: "Валер'ян Підмогильний", birth_year: 1901, death_year: 1937, nationality: "український", tags: ["урбанізм"], meta: { era: "XX" } }
]);

db.books.insertMany([
  { title: "Кобзар", author: "Тарас Шевченко", publication_year: Int32(1840), pages: Int32(238), isbn: "978-966-03-4421-6", genres: ["поезія", "романтизм"], available: true, stats: { borrows: 12 } },
  { title: "Лісова пісня", author: "Леся Українка", publication_year: Int32(1911), pages: Int32(128), isbn: "978-966-03-3918-2", genres: ["драма", "феєрія"], available: true, ratings: [{ user: "ivan_petrov", score: 5 }] },
  { title: "Захар Беркут", author: "Іван Франко", publication_year: Int32(1883), pages: Int32(256), isbn: "978-966-03-6127-5", genres: ["роман", "історична проза"], available: false, stats: { borrows: 7 } },
  { title: "Тіні забутих предків", author: "Михайло Коцюбинський", publication_year: Int32(1911), pages: Int32(96), isbn: "978-966-03-5214-3", genres: ["повість", "модернізм"], available: true, description: "Повість про кохання у Карпатах" },
  { title: "Хіба ревуть воли, як ясла повні", author: "Панас Мирний", publication_year: Int32(1880), pages: Int32(384), isbn: "978-966-03-4856-6", genres: ["роман", "реалізм"], available: true, tags: ["класика"] },
  { title: "Каменярі", author: "Іван Франко", publication_year: Int32(1878), pages: Int32(64), isbn: "978-966-03-7841-9", genres: ["поезія", "реалізм"], available: true, stats: { borrows: 4 } },
  { title: "Конотопська відьма", author: "Григорій Квітка-Основ'яненко", publication_year: Int32(1837), pages: Int32(112), isbn: "978-966-03-3762-1", genres: ["повість", "містика"], available: true, ratings: [{ user: "anna_melnyk", score: 4 }] },
  { title: "Маруся", author: "Григорій Квітка-Основ'яненко", publication_year: Int32(1834), pages: Int32(96), isbn: "978-966-03-4125-3", genres: ["повість", "сентименталізм"], available: false, stats: { borrows: 2 } },
  { title: "Камінний хрест", author: "Василь Стефаник", publication_year: Int32(1900), pages: Int32(48), isbn: "978-966-03-5427-7", genres: ["новела", "реалізм"], available: true, tags: ["мала проза"] },
  { title: "Intermezzo", author: "Михайло Коцюбинський", publication_year: Int32(1909), pages: Int32(72), isbn: "978-966-03-6843-4", genres: ["повість", "імпресіонізм"], available: true, description: "Новела-образ" }
]);

db.users.insertMany([
  { username: "ivan_petrov", email: "ivan.petrov@email.com", status: "active", borrowed_books: ["Кобзар"], profile: { city: "Київ" } },
  { username: "maria_kovalenko", email: "maria.kovalenko@email.com", status: "active", borrowed_books: ["Лісова пісня"], profile: { city: "Львів" } },
  { username: "oleksandr_sydorov", email: "alex.sydorov@email.com", status: "active", borrowed_books: [], roles: ["reader"] },
  { username: "anna_melnyk", email: "anna.melnyk@email.com", status: "active", borrowed_books: ["Хіба ревуть воли, як ясла повні"], profile: { city: "Луцьк" } },
  { username: "dmytro_bondar", email: "dmytro.bondar@email.com", status: "suspended", borrowed_books: ["Захар Беркут"], reason: "overdue" },
  { username: "sofia_tkachenko", email: "sofia.t@email.com", status: "active", borrowed_books: ["Тіні забутих предків"], roles: ["reader", "vip"] },
  { username: "andrii_moroz", email: "andrii.m@email.com", status: "active", borrowed_books: [], profile: { city: "Одеса" } },
  { username: "olena_kravchenko", email: "olena.k@email.com", status: "active", borrowed_books: ["Каменярі"], roles: ["reader"] },
  { username: "maksym_shevchuk", email: "maksym.s@email.com", status: "suspended", borrowed_books: [], reason: "inactive" },
  { username: "iryna_polischuk", email: "iryna.p@email.com", status: "active", borrowed_books: ["Intermezzo"], profile: { city: "Харків" } }
]);

({
  books: db.books.countDocuments(),
  authors: db.authors.countDocuments(),
  users: db.users.countDocuments()
});

![Наповнення колекцій](./screenshots/02_documents_inserted.png)

### 2.4. Базові операції CRUD
db.books.insertOne({
  title: "Тимчасова книга",
  author: "Тест",
  publication_year: Int32(2020),
  pages: Int32(150),
  genres: ["тест"],
  available: false,
  temp: true
});

db.books.find({ available: true });
db.books.find({ pages: { $gt: 100 } }, { title: 1, pages: 1, _id: 0 });
db.books.find({
  $and: [
    { available: true },
    { $or: [{ author: "Тарас Шевченко" }, { genres: "романтизм" }] }
  ]
});

db.books.updateOne({ title: "Кобзар" }, { $set: { available: false }, $inc: { "stats.borrows": 1 } });
db.books.updateMany({ publication_year: { $lt: 1850 } }, { $set: { era: "early_classic" } });

db.books.deleteOne({ temp: true });
db.books.find({ temp: true }).count();

![CRUD-операції](./screenshots/03_crud_operations.png)

### 2.5. Індексація та порівняння швидкості
const beforeStats = db.books.find({ author: "Іван Франко" }).explain("executionStats").executionStats;
({
  stage: beforeStats.executionStages.stage,
  docsExamined: beforeStats.totalDocsExamined,
  executionTimeMillis: beforeStats.executionTimeMillis
});

db.books.createIndex({ title: 1 });
db.books.createIndex({ author: 1, publication_year: -1 });
db.books.createIndex({ isbn: 1 }, { unique: true });
db.books.getIndexes();

const afterStats = db.books.find({ author: "Іван Франко" }).explain("executionStats").executionStats;
({
  stage: afterStats.executionStages.stage,
  docsExamined: afterStats.totalDocsExamined,
  executionTimeMillis: afterStats.executionTimeMillis
});

![Індекси та executionStats](./screenshots/04_indexes_explain.png)

## 3. Висновки
Локально розгорнуто MongoDB та виконано завдання Рівня 1 для бази library: створено 3 колекції з початковою валідацією, додано по 10 документів із вкладеними структурами, перевірено CRUD-запити та підтверджено перехід з повного сканування (COLLSCAN) на індексний пошук після створення простого, складеного й унікального індексів.

## 4. Відповіді на контрольні запитання

1. У чому полягають основні відмінності між реляційними та документоорієнтованими базами даних? Коли доцільно використовувати кожен підхід?
Реляційні БД використовують жорстку табличну схему, нормалізацію, зовнішні ключі та JOIN — доцільні для фінансів, бухгалтерії, складних транзакцій і строгих інваріантів. Документоорієнтовані (MongoDB) зберігають BSON-документи з гнучкою схемою та вкладеними масивами — доцільні для каталогів, профілів, CMS, подій і горизонтального масштабування.

2. Що таке BSON і чим він відрізняється від JSON? Які переваги дає використання BSON у MongoDB?
BSON (Binary JSON) — бінарний формат представлення документів. На відміну від текстового JSON, він підтримує додаткові типи (ObjectId, ISODate, Int32/Int64, Decimal128, бінарні дані) та містить префікси довжини, що прискорює парсинг і навігацію по полях.

3. Поясніть концепцію денормалізації в контексті баз даних NoSQL. Які переваги та недоліки цього підходу?
Денормалізація — це навмисне вкладення або дублювання пов'язаних даних у документах. Переваги: менше JOIN, швидше читання, атомарніше оновлення в межах одного документа. Недоліки: більше місця, ризик неузгодженості та складніша синхронізація при оновленні спільних даних.

4. Як працює агрегаційний конвеєр у MongoDB? Опишіть основні етапи та їх призначення.
Агрегаційний конвеєр — послідовність етапів обробки документів, де вихід одного етапу передається в наступний. Основні етапи: $match (фільтрація), $project (проєкція/обчислення полів), $unwind (розгортання масивів), $group (групування й агрегації), $sort (сортування), $lookup (об'єднання з іншою колекцією), $limit / $skip (обмеження/пагінація).

5. Що таке індекси в MongoDB і як вони впливають на продуктивність запитів? Які типи індексів підтримує MongoDB?
Індекси — структури (переважно B-tree), які зменшують кількість просканованих документів (COLLSCAN -> IXSCAN), але споживають RAM/диск і уповільнюють запис/оновлення. Підтримуються прості, складені (compound), унікальні, багатоключові (multikey), текстові (text), геопросторові (2dsphere), TTL, часткові (partial) та wildcard-індекси.

6. Поясніть різницю між операторами updateOne, updateMany та replaceOne. Коли використовувати кожен з них?
updateOne змінює перший знайдений документ за операторами оновлення ($set, $inc, $push). updateMany застосовує оператори оновлення до всіх документів, що задовольняють фільтр. replaceOne повністю замінює тіло одного документа (зберігаючи _id) на новий об'єкт — поля, відсутні в новому документі, зникають. Використовують за сценарієм: точкове оновлення, масове оновлення або повний перезапис документа.

7. Що таке схеми перевірки в MongoDB і як вона реалізується через схему JSON?
Схеми перевірки (валідація) — правила на рівні колекції, які контролюють структуру, обов'язкові поля та типи даних під час insert/update. Реалізуються через validator: { $jsonSchema: { ... } } у db.createCollection() або collMod.

8. Як реалізувати зв'язки між документами в MongoDB? Порівняйте підходи з вбудованими документами та посиланнями.
Зв'язки реалізуються через вбудовані документи/масиви (embedding) або посилання за _id / author_id (referencing + $lookup). Вбудовування краще для 1:1 або обмежених 1:N з частим спільним читанням; посилання — для великих колекцій, M:N або даних, що часто змінюються незалежно.

9. Що таке текстовий індекс і як він використовується для повнотекстового пошуку?
Індекс типу text індексує слова у вказаних текстових полях і дозволяє шукати через $text: { $search: ... } з оцінкою релевантності (textScore). Має обмеження: зазвичай один текстовий індекс на колекцію та залежність від мовних правил/стемінгу.

10. Опишіть стратегії масштабування MongoDB. Що таке шардинг і реплікація?
Реплікація (Replica Set) об'єднує кілька вузлів з одним primary та secondary-копіями для відмовостійкості й читання. Шардинг (Sharding) розподіляє дані за ключем шарду між кількома шардами для горизонтального масштабування обсягу даних і пропускної здатності запису.