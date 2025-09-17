# Введение

В данной статье мы поговорим о типах тестов и их назначении. Также разберём принципы методологии **TDD**. Материал статьи основан не только на книге *«Паттерны разработки на Python: TDD, DDD и событийно-ориентированная архитектура»*, но и на книгах *«Микросервисы. Паттерны разработки и рефакторинга»* и *«Экстремальное программирование: разработка через тестирование»*.

## Типы тестов

В книге *«Микросервисы. Паттерны разработки и рефакторинга»* вводятся 4 уровня тестов:

1. **Модульные тесты** (Unit Tests)
2. **Интеграционные тесты** (Integration Tests)
3. **Компонентные тесты** (Component Tests)
4. **Сквозные тесты** или **E2E тесты** (End-to-End Tests)

Давайте рассмотрим каждый из этих типов.

---

### 1. Модульные тесты

Модульные тесты применяются для проверки поведения отдельных компонентов приложения. В них мы проверяем **инварианты**, **граничные условия** и другие особенности логики. Важно, что такие тесты **не взаимодействуют с внешними системами** — например, с СУБД или брокером сообщений.

Поскольку архитектура нашего проекта предполагает использование **фейковых реализаций портов**, мы можем подключать их через **инъекции зависимостей**. Это позволяет изолировать тестируемый код от внешней инфраструктуры.

Пример — фейковый репозиторий:

```cpp
/// @brief Фейковый репозиторий для тестирования.
class FakeRepository final : public Domain::IUpdatableRepository
{
public:
    FakeRepository() = default;

    /// @param init Инициализирующий список продуктов.
    FakeRepository(const std::vector<Domain::ProductPtr>& init)
    {
        for (const auto& prod : init)
            _skuByProduct.insert({prod->GetSKU(), prod});
    }

    /// @brief Добавляет или обновляет продукт в репозитории.
    void Add(Domain::ProductPtr product) override
    {
        _skuByProduct.insert_or_assign(product->GetSKU(), product);
    }

    /// @brief Получает продукт по артикулу.
    [[nodiscard]] Domain::ProductPtr Get(const std::string& SKU) override
    {
        auto it = _skuByProduct.find(SKU);
        return (it != _skuByProduct.end()) ? it->second : nullptr;
    }

    /// @brief Получает продукт по ссылке на партию.
    [[nodiscard]] Domain::ProductPtr GetByBatchRef(const std::string& batchRef) override
    {
        for (const auto& [_, product] : _skuByProduct)
            if (product->GetBatch(batchRef) != std::nullopt)
                return product;
        return nullptr;
    }

    /// @brief Обновляет продукт (используется TrackingRepository).
    void Update(Domain::ProductPtr product, int) override
    {
        _skuByProduct.insert_or_assign(product->GetSKU(), product);
    }

    std::unordered_map<std::string, Domain::ProductPtr> _skuByProduct;
};
```

Фейковая реализация `Unit of Work`:

```cpp
/// @brief Фейковая реализация Unit of Work для тестирования.
class FakeUnitOfWork final : public ServiceLayer::UoW::AbstractUnitOfWork
{
public:
    FakeUnitOfWork() : AbstractUnitOfWork(_repo) {}

    /// @brief Получение сессии базы данных.
    /// @return Всегда возвращает std::nullopt.
    std::optional<Poco::Data::Session> GetSession() noexcept { return std::nullopt; }

private:
    FakeRepository _repo;
};
```

Применение в тесте:

```cpp
class Handlers_TestAddBatch : public testing::Test
{
public:
    static void SetUpTestSuite()
    {
        ServiceLayer::MessageBus::Instance()
            .SetCommandHandler<Allocation::Domain::Commands::CreateBatch>(
                ServiceLayer::Handlers::AddBatch);
    }
};

TEST_F(Handlers_TestAddBatch, test_for_new_product)
{
    FakeUnitOfWork uow;
    ServiceLayer::MessageBus::Instance().Handle(
        std::make_shared<Domain::Commands::CreateBatch>("b1", "CRUNCHY-ARMCHAIR", 100), uow);

    EXPECT_TRUE(uow.GetProductRepository().Get("CRUNCHY-ARMCHAIR"));
    EXPECT_TRUE(uow.IsCommited());
}
```

В этом тесте мы проверяем работу обработчика сообщений в шине. При этом вместо настоящего `Unit of Work`, который работает с базой данных и транзакциями, используется фейковая реализация.

### 2. Интеграционные тесты

Интеграционные тесты проверяют корректность взаимодействия нашей системы с внешними элементами — например, с **СУБД**.
Для подготовки инфраструктуры удобно использовать **фикстуры**, которые настраивают окружение перед тестами и очищают его после.

Пример фикстуры для работы с PostgreSQL:

```cpp
/// @brief Фикстура для инициализации БД.
class Database_Fixture : public testing::Test
{
public:
    /// @brief Настраивает пул сессий и регистрирует PostgreSQL коннектор.
    static void SetUpTestSuite()
    {
        if (auto& sessionPool = Adapters::Database::SessionPool::Instance();
            !sessionPool.IsConfigured())
        {
            auto config = ReadDatabaseConfigurations();
            sessionPool.Configure(config);
            Poco::Data::PostgreSQL::Connector::registerConnector();
        }
    }

protected:
    void SetUp() override
    {
        _session = Adapters::Database::SessionPool::Instance().GetSession();
        _session.begin();
    }

    void TearDown() override
    {
        try
        {
            _session.rollback();
        }
        catch (...)
        {
        }
    }

    Poco::Data::Session _session{Adapters::Database::SessionPool::Instance().GetSession()};
};
```

Пример теста с использованием фикстуры:

```cpp
TEST_F(Database_Fixture, test_get_by_batchref)
{
    Adapters::Repository::SqlRepository repo(_session);

    Domain::Batch b1("b1", "sku1", 100);
    Domain::Batch b2("b2", "sku1", 100);
    Domain::Batch b3("b3", "sku2", 100);

    auto p1 = std::make_shared<Domain::Product>("sku1", std::vector<Domain::Batch>{b1, b2});
    auto p2 = std::make_shared<Domain::Product>("sku2", std::vector<Domain::Batch>{b3});

    repo.Add(p1);
    repo.Add(p2);

    EXPECT_EQ(repo.GetByBatchRef("b2"), p1);
    EXPECT_EQ(repo.GetByBatchRef("b3"), p2);
}
```

В этом тесте мы проверяем корректную работу **SQL-репозитория**:
объекты должны сохраняться в БД и загружаться обратно.

Так как в фикстуре сессия базы данных открывается, но изменения не фиксируются (`rollback` в `TearDown`), все изменения откатываются, и база остаётся в чистом состоянии для следующих тестов.

### 3. Компонентные тесты

Компонентные тесты применяются для проверки самодостаточных единиц приложения.
В контексте микросервисной архитектуры такой единицей обычно является отдельный сервис.

При проведении компонентных тестов взаимодействующие с тестируемым сервисом системы заменяются заглушками или упрощёнными эмуляторами, чтобы протестировать работу компонента в изоляции.

В нашем случае мы разрабатываем один сервис, поэтому компонентные тесты как отдельный уровень тестирования не применяются.

### 4. Сквозные тесты

Сквозные тесты (end-to-end, **E2E**) применяются для проверки работы приложения в более широком смысле.
На этом уровне система рассматривается как **«чёрный ящик»**: тесты взаимодействуют с ней только через предоставленные API, проверяя корректность поведения с точки зрения внешнего клиента.

В нашем проекте для написания E2E-тестов используется **Python**. Ниже приведены примеры:

```python
def test_happy_path_returns_202_and_batch_is_allocated():
    orderid = random_orderid()
    sku, othersku = random_sku(), random_sku("other")
    earlybatch = random_batchref(1)
    laterbatch = random_batchref(2)
    otherbatch = random_batchref(3)

    api_client.post_to_add_batch(laterbatch, sku, 100, "2011-01-02T00:00:00")
    api_client.post_to_add_batch(earlybatch, sku, 100, "2011-01-01T00:00:00")
    api_client.post_to_add_batch(otherbatch, othersku, 100, None)

    r = api_client.post_to_allocate(orderid, sku, qty=3)
    assert r.status_code == 202

    r = api_client.get_allocation(orderid)
    assert r.ok
    assert r.json() == [{"sku": sku, "batchref": earlybatch}]


def test_unhappy_path_returns_400_and_error_message():
    unknown_sku, orderid = random_sku(), random_orderid()

    r = api_client.post_to_allocate(
        orderid, unknown_sku, qty=20, expect_success=False
    )
    assert r.status_code == 400
    assert r.json()["message"] == f"Invalid SKU: {unknown_sku}"

    r = api_client.get_allocation(orderid)
    assert r.status_code == 404
```

## Количество тестов

Для описания распределения тестов по уровням часто используют геометрические фигуры. Наиболее распространены три формы:

* **Пирамида**
* **Трапеция**
* **Перевёрнутая пирамида**

Уровни тестов располагаются послойно: начиная с **модульных тестов** в основании и заканчивая **E2E-тестами** на вершине.

Каждая фигура отражает пропорцию тестов в системе:

* **Пирамида** — основное количество приходится на модульные тесты, меньше — на интеграционные, ещё меньше — на компонентные и совсем немного на E2E.
* **Трапеция** — упор делается на интеграционные тесты, при этом модульных относительно меньше.
* **Перевёрнутая пирамида** — большая часть тестов пишется на уровне E2E, при этом модульные тесты практически отсутствуют.

Перевёрнутая пирамида считается **антипаттерном**, так как такие тесты:

* выполняются медленно,
* охватывают систему слишком широко,
* сложно поддерживаются.

Наиболее предпочтительной формой считается **пирамида**, где основное количество проверок приходится именно на модульный уровень.

## Методология TDD

**«Чистый код, который работает»** — краткая формулировка Рона Джеффриса, которая хорошо передаёт цель TDD: писать корректный, удобный для поддержки код.

### Почему TDD

* даёт предсказуемый процесс разработки;
* позволяет итеративно искать лучшие решения;
* повышает надёжность продукта;
* облегчает совместную работу в команде;
* упрощает рефакторинг и сопровождение.

### Два основных правила TDD

1. **Новый код пишется только после того, как создан автоматизированный тест, который изначально падает.**
2. **Любое дублирование кода устраняется как можно скорее.**

Эти правила влекут за собой требования к процессу и окружению: быстрый цикл сборки/запуска тестов, ответственность разработчиков за тесты, архитектура с малосвязанными компонентами.

### Цикл разработки в TDD

1. **Red** — написать небольшой тест, который не проходит.
2. **Green** — реализовать минимально необходимый код, чтобы тест прошёл.
3. **Refactor** — улучшить структуру и устранить дублирование, сохранив проход тестов.

Цикл повторяется до достижения требуемой функциональности.
