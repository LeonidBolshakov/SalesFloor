# Описание классов

```mermaid
classDiagram
    
    class CheckoutCounter {
        __init__(clock: SimulationClock)
        _queue: list[Customer]
        is_open(): bool
        open(): bool
        close(): bool
        get_stats(): Stats
        append(buyer: Customer): None
        popleft(): bool
        is_empty(): bool
        len(): int
    }
    note for CheckoutCounter "Касса торгового зала"
    CheckoutCounter --> SimulationClock
    CheckoutCounter --> Stats
    CheckoutCounter --> Customer
    
    class CheckoutCounters {
        __init__(number_of_checkout_counters: int)
        _checkout_counters: list[CheckoutCounter]
        len(): int
    }
    note for CheckoutCounters "Все кассы торгового зала"
        CheckoutCounters --> CheckoutCounter

    class Customer{
        arrival_time: int
        queue_entry_time: int
        departure_time: int
        time_in_queue(): int
    }
    note for Customer "Покупатель"
    
    class SalesArea {
        __init__(clock: SimulationClock, scenario: SimulatorScenario)
        _buyers: set[Customer]
        is_buyer_in_sales_area(): bool
        add(buyer: Customer): None
        discard(buyer: Customer): None
        len(): int
        get_stats()
    }
    note for SalesArea  "Покупатели в торговом зале"
    SalesArea --> SimulationClock
    SalesArea --> SimulationScenario
    SalesArea --> Customer
    
    class SalesAreaWidget {
        _sales_area = SalesArea()
        _checkout_counters = CheckoutCounters()
    }
    SalesAreaWidget --> SalesArea
    SalesAreaWidget --> CheckoutCounters
    note for SalesAreaWidget "Отображение касс, очередей и тогового зала"
    
    class SimulationClock {
        __init__(time_step_seconds: float | int = 1)
        now: int
    }
    note for SimulationClock "Дискретный таймер"
    
    class Stats{
        <<dataclass>>
        customer_number: int
        customer_max: int
        average_waiting_time: float
    }
    note for Stats "Статистика кассы"
    
    class SimulationScenario{
        <<dataclass>>
        arrival_rate: Callable
        shopping_duration: Callable
        checkout_strategy: Callable
    }  
    note for SimulationScenario "Правила потока покупателей"
```
# Действия покупателя

```mermaid
flowchart TD
    A["Покупатель пришёл в торговый зал"] --> B["Некоторое время выбирал продукты"]
    B --> C["Выбрал кассу"]
    C --> D["Встал в очередь"]
    D --> E(["Расплатился и вышел"])

    A --> F(["Ушёл"])
    B --> G(["Оставил продукты и ушёл"])
    D --> H(["Оставил продукты и ушел"])

    classDef success fill:#def4e8,stroke:#64ac88,color:#17603e
    classDef exit fill:#fff0e8,stroke:#e2a48d,color:#7c3824
    class E success
    class F,G,H exit
```
