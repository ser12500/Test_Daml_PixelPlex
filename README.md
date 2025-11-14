# TestPixelPlex - Система аренды велосипедов на Daml

Проект демонстрирует систему аренды велосипедов, реализованную на платформе Daml. Система включает в себя полный жизненный цикл аренды: от создания велосипеда до завершения аренды.

## Описание

Система состоит из трех основных шаблонов контрактов:
- **Bike** - контракт велосипеда
- **BikeRentalProposal** - предложение об аренде
- **BikeRentalAgreement** - соглашение об аренде

## Визуализация дерева транзакций

![Дерево транзакций](image/image.png)

## Детальное дерево транзакций

Ниже представлено детальное дерево всех транзакций, выполняемых в системе:

### TX 0 - Создание велосипеда

```
TX 0 1970-01-01T00:00:00Z (Test:13:14)
#0:0
│   consumed by: #1:0
│   referenced by #1:0
│   disclosed to (since): 'BikeProvider' (0)
└─> 'BikeProvider' creates BikeRental:Bike
                with
                  bikeId = "bike-123"; provider = 'BikeProvider'
```

**Описание:** Провайдер создает контракт велосипеда с идентификатором "bike-123".

---

### TX 1 - Создание предложения об аренде

```
TX 1 1970-01-01T00:00:00Z (Test:18:18)
#1:0
│   disclosed to (since): 'BikeProvider' (1)
└─> 'BikeProvider' exercises RentProposal on #0:0 (BikeRental:Bike)
                with
                  customer = 'Customer'
    children:
    #1:1
    │   consumed by: #2:0
    │   referenced by #2:0
    │   disclosed to (since): 'BikeProvider' (1), 'Customer' (1)
    └─> 'BikeProvider' creates BikeRental:BikeRentalProposal
                        with
                          bike =
                            (BikeRental:Bike with
                               bikeId = "bike-123"; provider = 'BikeProvider');
                          provider = 'BikeProvider';
                          customer = 'Customer'
                           #1:2
      │   disclosed to (since): 'BikeProvider' (1)
      └─> 'BikeProvider' exercises Archive on #0:0 (BikeRental:Bike)
```

**Описание:** Провайдер создает предложение об аренде для клиента. Контракт велосипеда (#0:0) потребляется, создается новое предложение (#1:1).

---

### TX 2 - Принятие предложения

```
TX 2 1970-01-01T00:00:00Z (Test:21:19)
#2:0
│   disclosed to (since): 'BikeProvider' (2), 'Customer' (2)
└─> 'Customer' exercises Accept_Proposal on #1:1 (BikeRental:BikeRentalProposal)
    children:
    #2:1
    │   consumed by: #3:0
    │   referenced by #3:0
    │   disclosed to (since): 'BikeProvider' (2), 'Customer' (2)
    └─> 'BikeProvider' and 'Customer' create BikeRental:BikeRentalAgreement
                                    with
                                      bike =
                                        (BikeRental:Bike with
                                           bikeId = "bike-123"; provider = 'BikeProvider');
                                      provider = 'BikeProvider';
                                      customer = 'Customer'
                                        #2:2
      │   disclosed to (since): 'BikeProvider' (2), 'Customer' (2)
      └─> 'BikeProvider' exercises Archive on #1:1 (BikeRental:BikeRentalProposal)
```

**Описание:** Клиент принимает предложение об аренде. Предложение (#1:1) потребляется, создается соглашение об аренде (#2:1), подписанное обеими сторонами.

---

### TX 3 - Завершение аренды

```
TX 3 1970-01-01T00:00:00Z (Test:24:22)
#3:0
│   disclosed to (since): 'BikeProvider' (3), 'Customer' (3)
└─> 'Customer' exercises Close_Agreement on #2:1 (BikeRental:BikeRentalAgreement)
    children:
    #3:1
    │   disclosed to (since): 'BikeProvider' (3), 'Customer' (3)
    └─> 'BikeProvider' creates BikeRental:Bike
                        with
                          bikeId = "bike-123"; provider = 'BikeProvider'
                             #3:2
      │   disclosed to (since): 'BikeProvider' (3), 'Customer' (3)
      └─> 'BikeProvider' and 'Customer' exercise Archive on #2:1 (BikeRental:BikeRentalAgreement)
```

**Описание:** Клиент завершает аренду. Соглашение (#2:1) потребляется, велосипед возвращается в доступное состояние (#3:1).

---

## Результат выполнения

**Активные контракты:** `#3:1` (BikeRental:Bike)

**Возвращаемое значение:** `{}`

**Trace ID:** `00b1a60c96c35ff84c28815bb248c8984c329c21d9ebd0d3802ada7051a6231cf4`

---

## Запуск проекта

### Требования

- Daml SDK версии 2.10.2 или выше

### Команды

1. **Запуск sandbox и navigator:**
   ```bash
   daml start
   ```

2. **Только navigator:**
   ```bash
   daml navigator server
   ```

3. **Компиляция проекта:**
   ```bash
   daml build
   ```

4. **Запуск скрипта инициализации:**
   ```bash
   daml script --script-name Test:setup
   ```

---

## Структура проекта

```
TestPixelPlex/
├── daml/
│   ├── BikeRental.daml    # Основные шаблоны контрактов
│   └── Test.daml          # Скрипт инициализации
├── image/
│   └── image.png          # Визуализация дерева транзакций
├── daml.yaml              # Конфигурация проекта
└── README.md              # Документация
```

---

## Участники (Parties)

- **BikeProvider** - Провайдер велосипедов
- **Customer** - Клиент, арендующий велосипед
