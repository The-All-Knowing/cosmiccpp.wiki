Материал параграфа основан на книгах: *«Паттерны разработки на Python: TDD, DDD и событийно-ориентированная архитектура»*, *«Микросервисы. Паттерны разработки и рефакторинга»* и *«Экстремальное программирование: разработка через тестирование»*.

## Методология TDD

_**Правила TDD:**_

1. **Новый код пишется только после того, как создан автоматизированный тест, который изначально падает.**
2. **Любое дублирование кода устраняется как можно скорее.**

Эти правила влекут за собой требования к процессу и окружению: быстрый цикл сборки/запуска тестов, ответственность разработчиков за тесты, архитектура с малосвязанными компонентами.

_**Цикл разработки в TDD:**_

1. **Red** — написать тест, который не проходит.
2. **Green** — реализовать минимально необходимый код, чтобы тест прошёл.
3. **Refactor** — улучшить структуру и устранить дублирование, сохранив проход тестов.

Цикл повторяется до достижения требуемой функциональности.

## Типы тестов

В книге *«Микросервисы. Паттерны разработки и рефакторинга»* вводятся уровни тестов:

1. **Модульные тесты** (Unit Tests)
2. **Интеграционные тесты** (Integration Tests)
3. **Компонентные тесты** (Component Tests)
4. **Сквозные тесты, E2E тесты** (End-to-End Tests)

### 1. Модульные тесты

Модульные тесты применяются для проверки поведения отдельных компонентов приложения. В них проверяются **инварианты**, **граничные условия** и другие особенности логики. Важно, что такие тесты **не взаимодействуют с внешними системами** — например, с СУБД или брокером сообщений.

Гексогональная архитектура позволяет использовать **фейковых реализаций портов** через **инъекции зависимостей**. Такой подход позволяет изолировать тестируемый код от внешней инфраструктуры.

_**Пример — фейковый репозиторий:**_

```cpp
namespace Allocation::Tests
{
    /// Фейковый репозиторий для тестирования.
    class FakeRepository final : public Domain::IUpdatableRepository
    {
    public:
        FakeRepository() = default;

        /// init - Инициализирующий список продуктов.
        FakeRepository(const std::vector<Domain::ProductPtr>& init)
        {
            for (const auto& prod : init)
                _skuByProduct.insert({prod->GetSKU(), prod});
        }

        /// Добавляет или обновляет продукт в репозитории.
        void Add(Domain::ProductPtr product) override
        {
            _skuByProduct.insert_or_assign(product->GetSKU(), product);
        }

        /// Получает продукт по артикулу.
        [[nodiscard]] Domain::ProductPtr Get(const std::string& SKU) override
        {
            auto it = _skuByProduct.find(SKU);
            return (it != _skuByProduct.end()) ? it->second : nullptr;
        }

        /// Получает продукт по ссылке на партию.
        [[nodiscard]] Domain::ProductPtr GetByBatchRef(const std::string& batchRef) override
        {
            for (const auto& [_, product] : _skuByProduct)
                if (product->GetBatch(batchRef) != std::nullopt)
                    return product;
            return nullptr;
        }

        /// Обновляет продукт (используется с TrackingRepository).
        void Update(Domain::ProductPtr product, int) override
        {
            _skuByProduct.insert_or_assign(product->GetSKU(), product);
        }

        std::unordered_map<std::string, Domain::ProductPtr> _skuByProduct;
    };
}
```

_**Фейковая реализация Unit of Work:**_

```cpp
namespace Allocation::Tests
{
    /// Фейковая реализация Unit of Work для тестирования.
    class FakeUnitOfWork final : public ServiceLayer::UoW::AbstractUnitOfWork
    {
    public:
        FakeUnitOfWork() : AbstractUnitOfWork(_repo) {}

        /// Получение сессии базы данных.
        /// Возвращает фейковую сессию подключения к базе данных.
        Poco::Data::Session GetSession() noexcept 
        {
            retrun new FakeSessionImpl("connection_string");
        }

    private:
        FakeRepository _repo;
    };
}
```

_**Пример теста:**_

```cpp
namespace Allocation::Tests
{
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
            Make<Domain::Commands::CreateBatch>("b1", "CRUNCHY-ARMCHAIR", 100), uow);

        /// Проверка обработчика в изоляции от инфраструктуры
        EXPECT_TRUE(uow.GetProductRepository().Get("CRUNCHY-ARMCHAIR"));
        EXPECT_TRUE(uow.IsCommited());
    }
}
```

### 2. Интеграционные тесты

Интеграционные тесты проверяют корректность взаимодействия компонентов системы с внешними элементами — например, с **СУБД**.
Для подготовки инфраструктуры удобно использовать **фикстуры**, которые настраивают окружение перед тестами и очищают его по завершению.

_**Пример фикстуры для работы с PostgreSQL:**_

```cpp
/// Фикстура для инициализации БД.
class Database_Fixture : public testing::Test
{
public:
    /// Настраивает пул сессий.
    static void SetUpTestSuite()
    {
        if (auto& sessionPool = Adapters::Database::SessionPool::Instance();
            !sessionPool.IsConfigured())
        {
            auto config = ReadDatabaseConfigurations();
            sessionPool.Configure(config);
        }
    }

protected:
    /// Выполняется перед выполнением каждого теста
    void SetUp() override
    {
        _session = Adapters::Database::SessionPool::Instance().GetSession();
        _session.begin();
    }

    /// Выполняется по завершению каждого теста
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

_**Пример интеграционного теста:**_

```cpp
namespace Allocation::Tests
{
    TEST_F(Database_Fixture, test_get_by_batchref)
    {
        Adapters::Repository::SqlRepository repo(_session);

        Domain::Batch b1("b1", "sku1", 100);
        Domain::Batch b2("b2", "sku1", 100);
        Domain::Batch b3("b3", "sku2", 100);

        auto p1 = std::make_shared<Domain::Product>("sku1", std::vector<Domain::Batch>{b1, b2});
        auto p2 = std::make_shared<Domain::Product>("sku2", std::vector<Domain::Batch>{b3});

        /// Сохраняем агрегаты в БД
        repo.Add(p1);
        repo.Add(p2);

        /// Проверяем работу SqlRepository
        /// Загружаем ранее сохранённые агрегаты 
        EXPECT_EQ(repo.GetByBatchRef("b2"), p1);
        EXPECT_EQ(repo.GetByBatchRef("b3"), p2);
    }
}
```

Так как в фикстуре сессия базы данных открывается, но изменения не фиксируются (`rollback` в `TearDown`), изменения откатываются в БД.

### 3. Компонентные тесты

Компонентные тесты применяются для проверки самодостаточных единиц приложения.
В контексте микросервисной архитектуры такой единицей обычно отдельный сервис.

При реализации компонентных тестов взаимодействующие с тестируемым сервисом системы заменяются заглушками или упрощёнными эмуляторами.

Описываемом проекте разрабатывается один сервис, поэтому компонентные тесты как отдельный уровень тестирования не применяются.

### 4. Сквозные тесты

**Сквозные тесты (end-to-end, E2E)** применяются для проверки работы всего приложения.
На этом уровне приложение рассматривается как «чёрный ящик»: тесты взаимодействуют с ним через API, проверяют корректность поведения с точки зрения внешнего клиента.

В проекте для написания e2e-тестов используется ЯП **Python**.

_**Пример e2e теста:**_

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
```

## Количество тестов

Для описания распределения колличества тестов по уровням используют геометрические фигуры. Наиболее распространены:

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
* широко охватывают систему,
* сложно поддерживаются.

В проекте придерживаемся пирамидальной стратегии: основной упор делаем на модульные тесты, дополняя их интеграционными и минимальным количеством E2E