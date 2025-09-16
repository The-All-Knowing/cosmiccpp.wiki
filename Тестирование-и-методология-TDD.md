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

### 4. Сквозные тесты


## Колличество тестов

## Методология TDD

