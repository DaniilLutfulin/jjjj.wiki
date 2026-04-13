was

# Нереляционная модель

## Графическое представление модели

![nosql_model](https://github.com/user-attachments/assets/1b85f076-2b03-490f-84bf-bebf34b89c7a)

---

**Robots**

```json
{
  "bsonType": "object",
  "required": [ "name", "status", "batteryLevel", "scanRadius", "weight", "groupId", "model", "createdAt", "updatedAt"],
  "properties": {
    "name": { "bsonType": "string" },

    "status": {
      "bsonType": "string",
      "enum": ["idle", "moving", "charging", "error", "offline"]
    },

    "batteryLevel": { "bsonType": "int", "minimum": 0, "maximum": 100 },
    "scanRadius": { "bsonType": "int" },
    "weight": { "bsonType": "int" },

    "groupId": { "bsonType": "objectId" },
    "groupName": { "bsonType": "string" },

    "model": { "bsonType": "string" },

    "lastKnownPosition": {
      "bsonType": "object",
      "required": ["x", "y"],
      "properties": {
        "x": { "bsonType": "int" },
        "y": { "bsonType": "int" }
      }
    },

    "currentTaskId": { "bsonType": ["objectId", "null"] },
    "currentTaskType": { "bsonType": "string" },

    "comments": { "bsonType": "string" },

    "createdAt": { "bsonType": "date" },
    "updatedAt": { "bsonType": "date" }
  }
}
```

---

**Groups**

```json
{
  "bsonType": "object",
  "required": ["name", "status", "createdAt", "updatedAt"],
  "properties": {
    "name": { "bsonType": "string" },
    "description": { "bsonType": "string" },

    "status": {
      "bsonType": "string",
      "enum": ["active", "inactive", "paused", "error"]
    },

    "createdAt": { "bsonType": "date" },
    "updatedAt": { "bsonType": "date" }
  }
}
```

---

**Tracks**

```json
{
  "bsonType": "object",
  "required": ["robotId", "point", "timestamp"],
  "properties": {
    "robotId": { "bsonType": "objectId" },
    "taskId": { "bsonType": ["objectId", "null"] },

    "point": {
      "bsonType": "object",
      "required": ["x", "y"],
      "properties": {
        "x": { "bsonType": "int" },
        "y": { "bsonType": "int" }
      }
    },

    "speed": { "bsonType": "double" },

    "target": {
      "bsonType": "object",
      "required": ["x", "y"],
      "properties": {
        "x": { "bsonType": "int" },
        "y": { "bsonType": "int" }
      }
    },

    "timestamp": { "bsonType": "date" }
  }
}
```

---

**Events**

```json
{
  "bsonType": "object",
  "required": ["robotId", "type", "priority", "timestamp"],
  "properties": {
    "robotId": { "bsonType": "objectId" },
    "taskId": { "bsonType": ["objectId", "null"] },

    "type": {
      "bsonType": "string",
      "enum": [
        "battery_low",
        "battery_critical",
        "obstacle_detected",
        "task_start",
        "task_complete",
        "task_failed",
        "error",
        "warning",
        "info",
        "position_update",
        "status_change"
      ]
    },

    "priority": { "bsonType": "int", "minimum": 1, "maximum": 5 },
    "message": { "bsonType": "string" },

    "position": {
      "bsonType": "object",
      "required": ["x", "y"],
      "properties": {
        "x": { "bsonType": "int" },
        "y": { "bsonType": "int" }
      }
    },

    "timestamp": { "bsonType": "date" }
  }
}
```

---

**Tasks**

```json
{
  "bsonType": "object",
  "required": ["groupId", "type", "taskStatus", "createdAt"],
  "properties": {
    "name": { "bsonType": "string" },
    "groupId": { "bsonType": "objectId" },
    "groupName": { "bsonType": "string" },

    "executionRobots": {
      "bsonType": "array",
      "items": {
        "bsonType": "object",
        "required": ["robotId", "assignedAt", "status"],
        "properties": {
          "robotId": { "bsonType": "objectId" },
          "assignedAt": { "bsonType": "date" },
          "removedAt": { "bsonType": ["date", "null"] },
          "status": {
            "bsonType": "string",
            "enum": ["assigned", "working", "completed", "removed"]
          }
        }
      }
    },

    "type": {
      "bsonType": "string",
      "enum": ["moveToTarget", "patrol", "scanRadius", "custom"]
    },

    "taskDetails": { "bsonType": "object" },

    "taskStatus": {
      "bsonType": "string",
      "enum": ["active", "paused", "completed", "cancelled", "failed"]
    },

    "plannedRoute": {
      "bsonType": "object",
      "properties": {
        "points": {
          "bsonType": "array",
          "items": {
            "bsonType": "array",
            "items": { "bsonType": "int" }
          }
        }
      }
    },

    "startTime": { "bsonType": "date" },
    "endTime": { "bsonType": ["date", "null"] },

    "createdAt": { "bsonType": "date" },
    "updatedAt": { "bsonType": "date" }
  }
}
```

---

**Obstacles**

```json
{
  "bsonType": "object",
  "required": ["points", "minX", "maxX", "minY", "maxY", "createdAt"],
  "properties": {
    "points": {
      "bsonType": "array",
      "items": {
        "bsonType": "array",
        "items": { "bsonType": "int" }
      }
    },

    "minX": { "bsonType": "int" },
    "maxX": { "bsonType": "int" },
    "minY": { "bsonType": "int" },
    "maxY": { "bsonType": "int" },

    "name": { "bsonType": "string" },
    "active": { "bsonType": "bool" },

    "createdAt": { "bsonType": "date" },
    "updatedAt": { "bsonType": "date" }
  }
}
```

---

**VisualLogs**

```json
{
  "bsonType": "object",
  "required": ["robotId", "gridFsFileId", "timestamp", "position"],
  "properties": {
    "robotId": { "bsonType": "objectId" },
    "taskId": { "bsonType": ["objectId", "null"] },

    "gridFsFileId": { "bsonType": "objectId" },

    "timestamp": { "bsonType": "date" },

    "position": {
      "bsonType": "object",
      "required": ["x", "y"],
      "properties": {
        "x": { "bsonType": "int" },
        "y": { "bsonType": "int" }
      }
    },

    "description": { "bsonType": "string" },
    "createdAt": { "bsonType": "date" }
  }
}
```



## Описание назначений коллекций, типов данных и оценка памяти полей

---

### 1. Robots

Коллекция хранит текущее состояние роботов, их принадлежность к группе, позицию и миссии.

**Поля:**
- **_id**: ObjectId (12 bytes)
- **name**: string (~128 bytes)
- **status**: string enum  
  (`idle`, `moving`, `charging`, `error`, `offline`) (~32 bytes)
- **batteryLevel**: int32 (4 bytes)
- **scanRadius**: int32 (4 bytes)
- **weight**: int32 (4 bytes)
- **groupId**: ObjectId (12 bytes)
- **groupName**: string (~128 bytes)
- **model**: string (~128 bytes)
- **lastKnownPosition**
  - x: int (4 bytes)
  - y: int (4 bytes)
- **currentTaskId**: ObjectId (12 bytes)
- **currentTaskType**: string (128 bytes)
- **comments**: string (512 bytes)
- **createdAt**: date (8 bytes)
- **updatedAt**: date (8 bytes)

**Итого:** Robot ≈ 1120 bytes  

**Индексы:**
- `(groupId ASC, status ASC, updatedAt DESC)`
- `(lastKnownPosition.x ASC, lastKnownPosition.y ASC)`

---

### 2. Groups

Коллекция групп роботов (логическая сегментация и управление приоритетами).

**Поля:**
- **_id**: ObjectId (12 bytes)
- **name**: string (~128 bytes)
- **description**: string (~512 bytes)
- **status**: string enum  
  (`active`, `inactive`, `paused`, `error`) (~32 bytes)
- **createdAt**: date (8 bytes)
- **updatedAt**: date (8 bytes)

**Итого:** Group ≈ 700 bytes  

---

### 3. Tracks

Коллекция треков движения роботов (история перемещений).

**Поля:**
- **_id**: ObjectId (12 bytes)
- **robotId**: ObjectId (12 bytes)
- **taskId**: ObjectId | null (12 bytes)
- **point**
  - x: int (4 bytes)
  - y: int (4 bytes)
- **speed**: double (8 bytes)
- **target**
  - x: int (4 bytes)
  - y: int (4 bytes)
- **timestamp**: date (8 bytes)

**Итого:** Track ≈ 68 bytes  

**Индексы:**
- `(point.x ASC, point.y ASC)`
- `(robotId ASC, timestamp DESC)`

---

### 4. Events

Коллекция событий, генерируемых роботами (телеметрия, ошибки, статусы, уведомления).

**Поля:**
- **_id**: ObjectId (12 bytes)
- **robotId**: ObjectId (12 bytes)
- **taskId**: ObjectId | null (12 bytes)
- **type**: string enum (~32 bytes)  
  (`battery_low`, `battery_critical`, `obstacle_detected`, `task_start`, `task_complete`, `task_failed`, `error`, `warning`, `info`, `position_update`, `status_change`)
- **priority**: int (4 bytes)
- **message**: string (~256 bytes)
- **position**
  - x: int (4 bytes)
  - y: int (4 bytes)
- **timestamp**: date (8 bytes)

**Итого:** Events ≈ 336 bytes  

**Индексы:**
- `(position.x ASC, position.y ASC)`
- `(robotId ASC, timestamp DESC)`

---

### 5. Tasks

Коллекция задач, назначаемых группам и роботам.

**Поля:**
- **_id**: ObjectId (12 bytes)
- **name**: string (~128 bytes)
- **groupId**: ObjectId (12 bytes)
- **groupName**: string (128 bytes)
- **executionRobots**: array of objects
  - robotId: ObjectId (12 bytes)
  - assignedAt: date (8 bytes)
  - removedAt: date | null (8 bytes)
  - status: string enum (~32 bytes) (`assigned`, `working`, `completed`, `removed`)
- **type**: string enum (~32 bytes) (`moveToTarget`, `patrol`, `scanRadius`, `custom`)
- **taskDetails**: объект (зависит от type)
  - Для `moveToTarget`:
    - targetPosition: объект
      - x: int (4 bytes)
      - y: int (4 bytes)
  - Для `patrol`:
    - route: массив объектов (8 bytes per point)
      - Каждый элемент: {x: int (4 bytes), y: int (4 bytes)}
    - until: date (8 bytes)
  - Для `scanRadius`:
    - center: объект
      - x: int (4 bytes)
      - y: int (4 bytes)
    - radius: int (4 bytes)
  - Для `custom`:
    - parameters: string(512 bytes)
- **taskStatus**: string enum (~32 bytes) (`active`, `paused`, `completed`, `cancelled`, `failed`)
- **plannedRoute**
  - points: array of [int, int] (8 bytes per point)
- **startTime**: date (8 bytes)
- **endTime**: date | null (8 bytes)
- **createdAt**: date (8 bytes)
- **updatedAt**: date (8 bytes)

**Итого:**  
Task ≈ 376 + 60×10 + 8×250 + 512 = **3360 bytes**

**Индексы:**
- `(groupId ASC, taskStatus ASC)`

---

### 6. Obstacles

Коллекция препятствий (зоны, полигоны, bounding boxes).

**Поля:**
- **_id**: ObjectId (12 bytes)
- **points**: array of [int, int] (8 bytes per point)
- **minX**: int (4 bytes)
- **maxX**: int (4 bytes)
- **minY**: int (4 bytes)
- **maxY**: int (4 bytes)
- **name**: string (~128 bytes)
- **active**: bool (~1 byte)
- **createdAt**: date (8 bytes)
- **updatedAt**: date (8 bytes)

**Итого:**  
Obstacle ≈ 205 + 160 = **365 bytes**

**Индексы:**
- `(minX ASC, maxX ASC, minY ASC, maxY ASC)`

---

### 7. Visual Logs

Коллекция визуальных логов (ссылки на GridFS + координаты наблюдения).

**Поля:**
- **_id**: ObjectId (12 bytes)
- **robotId**: ObjectId (12 bytes)
- **taskId**: ObjectId | null (12 bytes)
- **gridFsFileId**: ObjectId (12 bytes)
- **timestamp**: date (8 bytes)
- **position**
  - x: int (4 bytes)
  - y: int (4 bytes)
- **description**: string (~256 bytes)
- **createdAt**: date (8 bytes)

**Итого:** Metadata ≈ 349 bytes  

**Индексы:**
- `(robotId ASC, timestamp DESC)` — поддерживает быстрый поиск последних логов робота
- `(gridFsFileId ASC)` — связь с GridFS-файлом
- `(position.x ASC, position.y ASC)` — запросы по координатам

---

### 8. GridFS (файлы)

Используется для хранения бинарных данных (изображений).

**Структура:**
- `fs.files`
- `fs.chunks`

**fs.files:**
- **length**: int64 (8 bytes)
- **chunkSize**: int32 (4 bytes)
- **uploadDate**: date (8 bytes)
- **filename**: string (~128 bytes)
- **metadata**: object (variable)

**Итого:** ≈ 1 MB  

**fs.chunks:**
- **files_id**: ObjectId (12 bytes)
- **n**: int32 (4 bytes)
- **data**: binary (~255 KB)

---
## Оценка объема информации, хранимой в модели

### Описание пункта:

Оценка объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить все виды объектов; как общий объем зависит от количества объектов).

---

### Оценка объёма данных

- Robot ≈ 1120 bytes  
- Group ≈ 700 bytes  
- Track ≈ 68 bytes  
- Event ≈ 336 bytes  
- Task ≈ 3360 bytes (10 роботов, 250 точек маршрута)  
- Obstacle ≈ 365 bytes (20 вершин)  
- Visual logs:
  - Metadata ≈ 349 bytes  
  - Фото ≈ 1,048,576 bytes (1 MB)

---

Обозначения:

- **T** — число трек-точек  
- **M** — число миссий  
- **R** — число роботов  
- **G** — число групп  
- **O** — число препятствий (фиксировано: 100)  
- **E** — число событий  
- **F** — число фотографий  

---
**Общая формула объёма**

$$
S = 1120R + 700G + 365O + 68T + 336E + 3360M + 349F + 1{,}048{,}576F
$$

**Связи между величинами**

$$
M = \frac{T}{250}, \quad
G = M, \quad
R = 10G = \frac{T}{25}, \quad
E = 50M = \frac{T}{5}, \quad
F = 10M = \frac{T}{25}
$$

**Подстановка**

$$
S = 1120\frac{T}{25} + 700\frac{T}{250} + 365 \cdot 100 + 68T + 336\frac{T}{5} + 3360\frac{T}{250} + 349\frac{T}{25} + 1{,}048{,}576\frac{T}{25}
$$

**Упрощение**

$$
S = 44.8T + 2.8T + 36{,}500 + 68T + 67.2T + 13.44T + 13.96T + 41{,}943.04T
$$

$$
S = 42{,}153.24T + 36{,}500
$$

**Итог**
- Фото: 41 943T
- Остальные данные:  210.24T

---

## Избыточность данных

### Описание пункта:
Избыточность модели — отношение фактического объёма к «чистому».

---

### Удаляемые поля

**Robots: 256R**

- groupName → 128 bytes  
- currentTaskType → 128 bytes  

**Tracks: 16T**

- target → 8 bytes  
- speed → 8 bytes  

**Events: 20E**

- position → 8 bytes  
- taskId → 12 bytes  

**Tasks: 2528M**

- executionRobots → ~400 bytes  
- plannedRoute.points → 2000 bytes  
- name → 128 bytes  

**Obstacles: 16O**

- bounding box → 16 bytes  

**Visual Logs: 284F**

- description → 256 bytes  
- position → 8 bytes  
- taskId → 12 bytes  
- createdAt → 8 bytes  

---

### Подсчёт избыточности

**Robots:**

$$
256R = 256 \cdot \frac{T}{25} = 10.24T
$$

**Tracks:**

$$
16T
$$

**Events:**

$$
20E = 20 \cdot \frac{T}{5} = 4T
$$

**Tasks:**

$$
2528M = 2528 \cdot \frac{T}{250} = 10.112T
$$

**Obstacles:**

$$
16O = 1600
$$

**Visual logs:**

$$
284F = 284 \cdot \frac{T}{25} = 11.36T
$$

---

### Суммарная избыточность

$$
R_{\text{extra}}(T) =
10.24T + 16T + 4T + 10.112T + 11.36T + 1600
$$

$$
R_{\text{extra}}(T) = 51.712T + 1600
$$

---

### Итоговая избыточность модели

(без учёта фотографий)

$$
R(T) = \frac{210.24T}{(210.24 - 51.712)T}
$$

$$
R(T) \approx 1.33
$$

---

## Направление роста модели при увеличении количества объектов

В данной модели только одна сущность — **Tasks** влияет на рост других типов данных. Увеличение количества задач приводит к пропорциональному росту треков, событий и фотографий, тогда как увеличение количества роботов, групп или препятствий не вызывает такого эффекта.

Создание одной задачи приводит к появлению сразу нескольких типов данных:

**(Tracks)**: задача содержит маршрут или логику движения, при выполнении генерируется поток треков

**(Events)**: выполнение задачи сопровождается:

  * стартом/завершением
  * ошибками
  * статусами
  * телеметрией

Visual Logs: при выполнении задачи роботы делают фото, которые сохраняются в GridFS и логируются в Visual Logs

Obstacles, Robots, Groups: эти сущности вносят вклад в общий объём данных, но их количество не влияет на рост других типов данных

Если прикинуть, сколько треков, событий и фотографий создаёт одна задача, то можно оценить рост модели при увеличении количества задач. Тогда рост получается линейный и пропорциональный количеству задач.

---

## Примеры данных

### Robots
```javascript
{
  "_id": ObjectId("550e8400e29b41d4a716446655440002"),
  "name": "Robot-001",
  "status": "idle",
  "batteryLevel": 85,
  "scanRadius": 50,
  "weight": 150,
  "groupId": ObjectId("550e8400e29b41d4a716446655440001"),
  "groupName": "Group-A",
  "model": "Scout-X1",
  "lastKnownPosition": {"x": 100, "y": 200},
  "currentTaskId": ObjectId("550e8400e29b41d4a716446655440007"),
  "currentTaskType": "patrol",
  "comments": "Regular patrol unit",
  "createdAt": new Date("2024-01-15T09:00:00Z"),
  "updatedAt": new Date("2024-01-15T10:30:00Z")
}
```
### Groups

### Tasks
```javascript
{
  "_id": ObjectId("550e8400e29b41d4a716446655440007"),
  "name": "Patrol Mission",
  "groupId": ObjectId("550e8400e29b41d4a716446655440003"),
  "groupName": "Group-B",
  "executionRobots": [
    {
      "robotId": ObjectId("550e8400e29b41d4a716446655440004"),
      "assignedAt": new Date("2024-01-15T10:00:00Z"),
      "status": "working"
    },
    {
      "robotId": ObjectId("550e8400e29b41d4a716446655440005"),
      "assignedAt": new Date("2024-01-15T10:05:00Z"),
      "status": "assigned"
    }
  ],
  "type": "patrol",
  "taskDetails": {
    "route": [
      {"x": 0, "y": 0},
      {"x": 100, "y": 100},
      {"x": 200, "y": 50},
      {"x": 0, "y": 0}
    ],
    "until": new Date("2024-01-15T18:00:00Z")
  },
  "taskStatus": "active",
  "plannedRoute": {
    "points": [[0, 0], [100, 100], [200, 50], [0, 0]]
  },
  "startTime": new Date("2024-01-15T10:00:00Z"),
  "createdAt": new Date("2024-01-15T09:30:00Z"),
  "updatedAt": new Date("2024-01-15T10:30:00Z")
}
```

### Obstacles
```javascript
{
  "_id": ObjectId("550e8400e29b41d4a716446655440017"),
  "points": [
    [50, 50], [100, 50], [100, 100], [50, 100], [50, 50]
  ],
  "minX": 50,
  "maxX": 100,
  "minY": 50,
  "maxY": 100,
  "name": "Building Block A",
  "active": true,
  "createdAt": new Date("2024-01-15T08:00:00Z"),
  "updatedAt": new Date("2024-01-15T08:00:00Z")
}
```

### Tracks
```javascript
{
  "_id": ObjectId("550e8400e29b41d4a716446655440011"),
  "robotId": ObjectId("550e8400e29b41d4a716446655440004"),
  "taskId": ObjectId("550e8400e29b41d4a716446655440007"),
  "point": {"x": 100, "y": 200},
  "speed": 5.5,
  "target": {"x": 150, "y": 250},
  "timestamp": new Date("2024-01-15T10:30:00Z")
}
```

### Events
```javascript
{
  "_id": ObjectId("550e8400e29b41d4a716446655440018"),
  "robotId": ObjectId("550e8400e29b41d4a716446655440004"),
  "taskId": ObjectId("550e8400e29b41d4a716446655440007"),
  "type": "obstacle_detected",
  "priority": 2,
  "message": "Obstacle detected at position (120, 180)",
  "position": {"x": 120, "y": 180},
  "timestamp": new Date("2024-01-15T10:45:00Z")
}
```

### Visual_logs
```javascript
{
  "_id": ObjectId("550e8400e29b41d4a716446655440015"),
  "robotId": ObjectId("550e8400e29b41d4a716446655440004"),
  "taskId": ObjectId("550e8400e29b41d4a716446655440007"),
  "gridFsFileId": ObjectId("550e8400e29b41d4a716446655440014"),
  "timestamp": new Date("2024-01-15T10:45:00Z"),
  "position": {"x": 120, "y": 180},
  "description": "Obstacle detected at checkpoint",
  "createdAt": new Date("2024-01-15T10:45:00Z")
}
```

---

## Примеры запросов

### Список и фильтрация роботов

```python
db.robots.find({
  status: "idle",
  groupId: ObjectId("...")
}).sort({ updatedAt: -1 })
```

* Запросов: 1
* Сложность: O(log |robots|)
* Коллекции: robots

---

### Детали робота

```python
db.robots.findOne({ _id: ObjectId("...") })
db.visual_logs.find({ robotId: ObjectId("...") })
```

* Запросов: 2
* Сложность: O(log |robots|) + O(log |visual_logs|)
* Коллекции: robots, visual_logs

---

### Назначение задачи роботам

```python
# 1. создаём задачу для группы
db.tasks.insertOne({
  name: "New Mission",
  groupId: ObjectId("GROUP_ID"),
  type: "patrol",
  taskStatus: "active",
  executionRobots: [],
  plannedRoute: {
    points: [[0, 0], [10, 10]]
  },
  createdAt: new Date(),
  updatedAt: new Date()
})

# 2. назначаем задачу всем роботам группы
db.robots.updateMany(
  { groupId: ObjectId("GROUP_ID") },
  {
    $set: {
      currentTaskId: ObjectId("TASK_ID"),
      currentTaskType: "patrol"
    }
  }
)

# 3. добавляем роботов в задачу
db.tasks.updateOne(
  { _id: ObjectId("TASK_ID") },
  {
    $push: {
      executionRobots: {
        $each: []
      }
    }
  }
)
```

* Запросов: 3
* Сложность: O(log|N| + |robots_group|) — зависит от кол-ва роботов в группе
* Коллекции: tasks, robots

---

### Получение задачи и информации о назначенных роботах

```python
db.tasks.findOne(
  { _id: ObjectId("TASK_ID") },
  {
    name: 1,
    taskStatus: 1,
    executionRobots: 1
  }
)
```

* Запросов: 1
* Сложность: O(log |tasks|)
* Коллекции: tasks

---

### Получение всех задач группы с назначенными роботами

```python
db.tasks.find(
  { groupId: ObjectId("GROUP_ID") },
  {
    name: 1,
    taskStatus: 1,
    executionRobots: 1
  }
)
```

* Запросов: 1
* Сложность: O(log |tasks| + |tasks_group|) — поиск задач группы и возврат документов
* Коллекции: tasks


---


# Реляционная модель

## Графическое представление модели

![sql_model](https://github.com/user-attachments/assets/45a214f5-e172-4988-a1a7-160d6a1c3ee6)

## Описание назначений коллекций, типов данных и оценка памяти полей

### Groups

```sql
CREATE TABLE groups (
    id UUID PRIMARY KEY,        -- 16 B
    name VARCHAR(128),          -- ~128 B
    description TEXT,           -- ~512 B
    status VARCHAR(16),         -- ~16 B
    created_at TIMESTAMP,       -- 8 B
    updated_at TIMESTAMP        -- 8 B
);
```
Итого: ≈ 688 B

---

### Robots

```sql
CREATE TABLE robots (
    id UUID PRIMARY KEY,                     -- 16 B
    name VARCHAR(128),                       -- ~128 B
    status VARCHAR(16),                      -- ~16 B
    battery_level INT,                       -- 4 B
    group_id UUID REFERENCES groups(id),     -- 16 B
    model VARCHAR(128),                      -- ~128 B
    pos_x INT,                               -- 4 B
    pos_y INT,                               -- 4 B
    current_task_id UUID REFERENCES tasks(id), -- 16 B
    comments VARCHAR(512),                   -- 512 B
    created_at TIMESTAMP,                    -- 8 B
    updated_at TIMESTAMP                     -- 8 B
);
```

Итого: ≈ 860 B

---

### Tracks

```sql
CREATE TABLE tracks (
    id UUID PRIMARY KEY,              -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    task_id UUID REFERENCES tasks(id),    -- 16 B
    x INT,                            -- 4 B
    y INT,                            -- 4 B
    speed DOUBLE PRECISION,           -- 8 B
    target_x INT,                     -- 4 B
    target_y INT,                     -- 4 B
    timestamp TIMESTAMP               -- 8 B
);
```

Итого: ≈ 80 B

---

### Events

```sql
CREATE TABLE events (
    id UUID PRIMARY KEY,              -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    task_id UUID REFERENCES tasks(id),    -- 16 B
    type VARCHAR(32),                 -- ~32 B
    priority INT,                     -- 4 B
    message VARCHAR(256),             -- ~256 B
    pos_x INT,                        -- 4 B
    pos_y INT,                        -- 4 B
    timestamp TIMESTAMP               -- 8 B
);
```

Итого: ≈ 356 B

---

### Tasks

```sql
CREATE TABLE tasks (
    id UUID PRIMARY KEY,              -- 16 B
    name VARCHAR(128),                -- ~128 B
    group_id UUID REFERENCES groups(id), -- 16 B
    type VARCHAR(32),                 -- ~32 B
    status VARCHAR(32),               -- ~32 B
    -- Параметры для moveToTarget
    target_x INT,                     -- 4 B
    target_y INT,                     -- 4 B
    -- Параметры для patrol
    until_date TIMESTAMP,             -- 8 B
    -- Маршруты для patrol хранятся в таблице patrol_routes
    -- Параметры для scanRadius
    center_x INT,                     -- 4 B
    center_y INT,                     -- 4 B
    radius INT,                       -- 4 B
    -- Параметры для custom
    custom_parameters TEXT,           -- ~512 B
    start_time TIMESTAMP,             -- 8 B
    end_time TIMESTAMP,               -- 8 B
    created_at TIMESTAMP,             -- 8 B
    updated_at TIMESTAMP              -- 8 B
);
```

Итого: ≈ 800 B

---

### Task_Robots

```sql
CREATE TABLE task_robots (
    task_id UUID REFERENCES tasks(id),   -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    status VARCHAR(16),                 -- ~16 B
    assigned_at TIMESTAMP,              -- 8 B
    removed_at TIMESTAMP,               -- 8 B
    PRIMARY KEY (task_id, robot_id)
);
```

Итого: ≈ 64 B

---

### Task_Routes

```sql
CREATE TABLE task_routes (
    task_id UUID REFERENCES tasks(id), -- 16 B
    point_order INT,                   -- 4 B
    x INT,                             -- 4 B
    y INT,                             -- 4 B
    PRIMARY KEY (task_id, point_order)
);
```

Итого: ≈ 28 B

---

### PatrolRoutes

```sql
CREATE TABLE patrol_routes (
    task_id UUID REFERENCES tasks(id), -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    point_order INT,                   -- 4 B
    x INT,                             -- 4 B
    y INT,                             -- 4 B
    PRIMARY KEY (task_id, robot_id, point_order)
);
```

Итого: ≈ 44 B

---

### Obstacles

```sql
CREATE TABLE obstacles (
    id UUID PRIMARY KEY,      -- 16 B
    name VARCHAR(128),        -- ~128 B
    min_x INT,               -- 4 B
    max_x INT,               -- 4 B
    min_y INT,               -- 4 B
    max_y INT,               -- 4 B
    active BOOLEAN,          -- 1 B
    created_at TIMESTAMP     -- 8 B
);
```

Итого: ≈ 169 B

---

### Obstacle Points

```sql
CREATE TABLE obstacle_points (
    obstacle_id UUID REFERENCES obstacles(id), -- 16 B
    point_order INT,                          -- 4 B
    x INT,                                    -- 4 B
    y INT,                                    -- 4 B
    PRIMARY KEY (obstacle_id, point_order)
);
```

Итого: ≈ 28 B

---

### Visual Logs

```sql
CREATE TABLE visual_logs (
    id UUID PRIMARY KEY,               -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    task_id UUID REFERENCES tasks(id),   -- 16 B
    x INT,                             -- 4 B
    y INT,                             -- 4 B
    description VARCHAR(256),          -- ~256 B
    created_at TIMESTAMP               -- 8 B
);
```

Итого: ≈ 320 B

---

### Photos

```sql
CREATE TABLE photos (
    id UUID PRIMARY KEY,              -- 16 B
    robot_id UUID REFERENCES robots(id), -- 16 B
    task_id UUID REFERENCES tasks(id),   -- 16 B
    image BYTEA,                      -- ~1,048,576 B
    description VARCHAR(256),        -- ~256 B
    created_at TIMESTAMP             -- 8 B
);
```

Итого: ≈ 1,048,888 B

## Оценка объема информации, хранимой в модели

### Описание пункта:

Оценка объема информации, хранимой в модели (сколько потребуется памяти, чтобы сохранить все виды объектов; как общий объем зависит от количества объектов).

---

### Оценка объёма данных

**Обозначения**

- **T** — количество track-точек (ключевая переменная)
- **M** — количество задач (missions)
- **R** — количество роботов
- **G** — количество групп
- **E** — количество событий
- **P** — количество фотографий
- **L** — количество visual_logs
- **TR** — количество записей в task_robots
- **TP** — количество точек маршрутов (task_routes)
- **OP** — количество точек препятствий (obstacle_points)
- **O** — количество препятствий (фиксировано: 100)

---

### Размер одной записи

| Таблица | Размер |
|--------|--------|
| robots | 860 B |
| groups | 688 B |
| tracks | 80 B |
| events | 356 B |
| tasks | 800 B |
| task_robots | 64 B |
| task_routes | 28 B |
| patrol_routes | 44 B |
| obstacles | 169 B |
| obstacle_points | 28 B |
| visual_logs | 320 B |
| photos (с изображением) | 1,048,888 B |

---

**Допущения**

- 1 миссия = **250 track-точек**
- 1 миссия = **1 группа**
- 1 группа = **10 роботов**
- 1 миссия = **50 событий**
- 1 миссия = **10 фото**
- 1 миссия = **10 visual_logs**
- 1 миссия = **10 записей task_robots**
- 1 миссия = **250 точек маршрута**
- 1 миссия = **10 точек маршрута в patrol_routes**
- 1 препятствие = **20 точек**

---

**Выражение через T**

$$
M = \frac{T}{250},
G = \frac{T}{250},
R = \frac{T}{25},
E = \frac{T}{5},
P = \frac{T}{25},
L = \frac{T}{25},
TR = \frac{T}{25},
TP = T,
PR = \frac{T}{25},
OP = 2000
$$

**Общая формула объема**

$$
S =
860R + 688G + 80T + 356E + 800M + 64TR + 28TP + 44PR + 169O + 28OP + 320L + 1{,}048{,}888P
$$

**Подстановка**

$$
S =
860\frac{T}{25} + 688\frac{T}{250} + 80T + 356\frac{T}{5} + 800\frac{T}{250} + 64\frac{T}{25} + 28T + 44\frac{T}{25} + 169 \cdot 100 + 28 \cdot 2000 + 320\frac{T}{25} + 1{,}048{,}888\frac{T}{25}
$$


**Упрощение коэффициентов**

$$
\frac{860}{25} = 34.4,\quad
\frac{688}{250} = 2.752,\quad
\frac{356}{5} = 71.2
$$

$$
\frac{800}{250} = 3.2,\quad
\frac{64}{25} = 2.56,\quad
\frac{44}{25} = 1.76,\quad
\frac{320}{25} = 12.8
$$

$$
\frac{1{,}048{,}888}{25} = 41{,}955.52
$$


**Константа**

$$
169 \cdot 100 = 16{,}900
$$

$$
28 \cdot 2000 = 56{,}000
$$

$$
\text{Const} = 72{,}900
$$

**Итоговая формула**

$$
S(T) =
(34.4 + 2.752 + 80 + 71.2 + 3.2 + 2.56 + 28 + 1.76 + 12.8 + 41{,}955.52)T + 72{,}900
$$

$$
S(T) = 42{,}192.192T + 72{,}900
$$

**Итог**

- Фото: 41955.52T
- Остальные данные: 236.672T

---

## Избыточность данных

### Описание пункта:

Избыточность модели (отношение между фактическим объемом модели и «чистым» объемом данных).. У вас должна получится формула - зависимость избыточности от одной переменной (с числовыми коэффициентами).

---

### Удаляемые поля

**Robots: 48R**

* id: 16 bytes
* group_id: 16 bytes
* current_task_id: 16 bytes

**Groups: 16G**

* id: 16 bytes

**Tracks: 48T**

* id: 16 bytes
* robot_id: 16 bytes
* task_id: 16 bytes


**Events: 48E**

* id: 16 bytes
* robot_id: 16 bytes
* task_id: 16 bytes


**Tasks: 32M**

* id: 16 bytes
* group_id: 16 bytes


**Task_Robots: 32TR**

* task_id: 16 bytes
* robot_id: 16 bytes


**Task_Routes: 16TP**

* task_id: 16 bytes


**PatrolRoutes: 32PR**

* task_id: 16 bytes
* robot_id: 16 bytes


**Obstacles: 16O**

* id: 16 bytes


**Obstacle_Points: 16OP**

* obstacle_id: 16 bytes


**Visual Logs: 48L**

* id: 16 bytes
* robot_id: 16 bytes
* task_id: 16 bytes


**Photos: 48P**

* id: 16 bytes
* robot_id: 16 bytes
* task_id: 16 bytes

---

### Подсчёт избыточности

**Robots:**

$$
48R = 48 \cdot \frac{T}{25} = 1.92T
$$

**Groups:**

$$
16G = 16 \cdot \frac{T}{250} = 0.064T
$$

**Tracks:**

$$
48T
$$

**Events:**

$$
48E = 48 \cdot \frac{T}{5} = 9.6T
$$

**Tasks:**

$$
32M = 32 \cdot \frac{T}{250} = 0.128T
$$

**Task_Robots:**

$$
32TR = 32 \cdot \frac{T}{25} = 1.28T
$$

**Task_Routes:**

$$
16TP = 16T
$$

**PatrolRoutes:**

$$
32PR = 32 \cdot \frac{T}{25} = 1.28T
$$

**Obstacles:**

$$
16O = 1600
$$

**Obstacle_Points:**

$$
16OP = 16 \cdot 2000 = 32{,}000
$$

**Visual Logs:**

$$
48L = 48 \cdot \frac{T}{25} = 1.92T
$$

**Photos:**

$$
48P = 48 \cdot \frac{T}{25} = 1.92T
$$

---

**Суммарная избыточность**

$$
R_{\text{extra}}(T) =
1.92T + 0.064T + 48T + 9.6T + 0.128T + 1.28T + 16T + 1.28T + 1.92T + 1.92T + 1600 + 32{,}000
$$

$$
R_{\text{extra}}(T) =
82.112T + 33{,}600
$$

---

### Итоговая избыточность модели

(без учёта фотографий)

Полезный объём:

$$
236.672T
$$

Чистый объём:

$$
236.672T - 82.112T = 154.56T
$$

$$
R(T) = \frac{236.672T}{154.56T}
$$

$$
R(T) \approx 1.53
$$

---

## Направление роста модели при увеличении количества объектов

Увеличение количества объектов в следующих таблицах не порождает новые связанные таблицы:

* **robots**
* **groups**
* **obstacles**
* **events**

Их вклад линейный: добавляется одна строка на объект, не возникает новая зависимая структура.

В реляционной модели **tasks** каждая задача может расширить сразу несколько таблиц:

* **tracks** — точки маршрута и лог движения
* **events** — события выполнения
* **visual_logs** + **photos** — наблюдения и изображения
* **task_robots** — назначенные роботы
* **task_routes** — маршрутные точки
* **patrol_routes** — точки патрульного маршрута

При увеличении числа задач растёт набор связанных таблиц:

* **tracks** — линейно
* **events** — линейно
* **visual_logs** — линейно
* **photos** — линейно, но с большим объёмом данных
* **task_routes** — линейно
* **patrol_routes** — линейно
* **task_robots** — линейно

В реляционной модели основной рост обеспечивает отношение **tasks**. Рост задач ведёт к расширению не только таблицы **tasks**, но и набора связанных таблиц, в которых хранится маршрут, назначение роботов, события и бинарные данные.

---

## Примеры данных

### Groups

```
id: 550e8400-e29b-41d4-a716-446655440000
name: Alpha Group
description: Test group of robots
status: active
created_at: 2026-04-08 12:00:00
updated_at: 2026-04-08 12:00:00
```

---

### Robots

```
id: 550e8400-e29b-41d4-a716-446655440001
name: R-1
status: idle
battery_level: 87
group_id: 550e8400-e29b-41d4-a716-446655440000
model: Model-X
pos_x: 10
pos_y: 20
current_task_id: NULL
comments: Initial robot
created_at: 2026-04-08 12:00:00
updated_at: 2026-04-08 12:00:00
```

---

### Tracks

```
id: 550e8400-e29b-41d4-a716-446655440002
robot_id: 550e8400-e29b-41d4-a716-446655440001
task_id: NULL
x: 10
y: 20
speed: 1.5
target_x: 15
target_y: 25
timestamp: 2026-04-08 12:00:00
```

---

### Events

```
id: 550e8400-e29b-41d4-a716-446655440003
robot_id: 550e8400-e29b-41d4-a716-446655440001
task_id: NULL
type: INFO
priority: 1
message: Robot started
pos_x: 10
pos_y: 20
timestamp: 2026-04-08 12:00:00
```

---

### Tasks

```
id: 550e8400-e29b-41d4-a716-446655440004
name: Move Task
group_id: 550e8400-e29b-41d4-a716-446655440000
type: moveToTarget
status: pending
target_x: 100
target_y: 200
until_date: NULL
center_x: NULL
center_y: NULL
radius: NULL
custom_parameters: NULL
start_time: 2026-04-08 12:00:00
end_time: NULL
created_at: 2026-04-08 12:00:00
updated_at: 2026-04-08 12:00:00
```

---

### Task_Robots

```
task_id: 550e8400-e29b-41d4-a716-446655440004
robot_id: 550e8400-e29b-41d4-a716-446655440001
status: assigned
assigned_at: 2026-04-08 12:00:00
removed_at: NULL
```

---

### Task_Routes

```
task_id: 550e8400-e29b-41d4-a716-446655440004
point_order: 1
x: 10
y: 20
```

---

### PatrolRoutes

```
task_id: 550e8400-e29b-41d4-a716-446655440004
robot_id: 550e8400-e29b-41d4-a716-446655440001
point_order: 1
x: 5
y: 5
```

---

### Obstacles

```
id: 550e8400-e29b-41d4-a716-446655440005
name: Wall A
min_x: 0
max_x: 10
min_y: 0
max_y: 10
active: true
created_at: 2026-04-08 12:00:00
```

---

### Obstacle Points

```
obstacle_id: 550e8400-e29b-41d4-a716-446655440005
point_order: 1
x: 0
y: 0
```

---

### Visual Logs

```
id: 550e8400-e29b-41d4-a716-446655440006
robot_id: 550e8400-e29b-41d4-a716-446655440001
task_id: 550e8400-e29b-41d4-a716-446655440004
x: 12
y: 18
description: Detected obstacle
created_at: 2026-04-08 12:00:00
```

---

### Photos

```
id: 550e8400-e29b-41d4-a716-446655440007
robot_id: 550e8400-e29b-41d4-a716-446655440001
task_id: 550e8400-e29b-41d4-a716-446655440004
image: <binary data>
description: Sample image
created_at: 2026-04-08 12:00:00
```

---

## Примеры запросов

### Список и фильтрация роботов

```sql
SELECT *
FROM robots
WHERE status = 'idle'
  AND group_id = 'GROUP_ID'
ORDER BY updated_at DESC;
```

* Запросов: 1
* Сложность: O(log |robots|)
* Таблицы: robots

---

### Детали робота

```sql
SELECT *
FROM robots
WHERE id = 'ROBOT_ID';

SELECT *
FROM visual_logs
WHERE robot_id = 'ROBOT_ID'
ORDER BY created_at DESC;
```

* Запросов: 2
* Сложность: O(log |robots|) + O(log |visual_logs|)
* Таблицы: robots, visual_logs

---

### Назначение задачи роботам

```sql
INSERT INTO tasks (
  id, name, group_id, type, status, start_time, created_at, updated_at
) VALUES (
  'TASK_ID', 'New Mission', 'GROUP_ID', 'patrol', 'active', now(), now(), now()
);

UPDATE robots
SET current_task_id = 'TASK_ID'
WHERE group_id = 'GROUP_ID';

INSERT INTO task_robots (task_id, robot_id, status, assigned_at)
SELECT 'TASK_ID', id, 'assigned', now()
FROM robots
WHERE group_id = 'GROUP_ID';
```

* Запросов: 3
* Сложность: O(log |robots| + |robots_group|)
* Таблицы: tasks, robots, task_robots

---

### Получение задачи и информации о назначенных роботах

```sql
SELECT 
    t.id,
    t.name,
    t.status,
    r.id AS robot_id,
    r.name AS robot_name,
    r.status AS robot_status,
    r.battery_level,
    r.pos_x,
    r.pos_y
FROM tasks t
JOIN task_robots tr ON tr.task_id = t.id
JOIN robots r ON r.id = tr.robot_id
WHERE t.id = 'TASK_ID';
```

* Запросов: 1
* Сложность: O(log |tasks| + R_task · log |robots|) — поиск задачи, затем JOIN с task_robots (R_task записей) и robots по индексу
* Таблицы: tasks, task_robots, robots

---

### Получение всех задач группы с назначенными роботами

```sql
SELECT 
    t.id AS task_id,
    t.name AS task_name,
    t.status AS task_status,
    r.id AS robot_id,
    r.name AS robot_name
FROM tasks t
LEFT JOIN task_robots tr ON t.id = tr.task_id
LEFT JOIN robots r ON tr.robot_id = r.id
WHERE t.group_id = 'GROUP_ID';
```

* Запросов: 1
* Сложность: O(log |tasks| + |task_robots_group| · log |robots|) — поиск задач группы, затем JOIN с task_robots (|task_robots_group| записей) и robots
* Таблицы: tasks, task_robots, robots

---

# Сравнение моделей

## Удельный объем информации

Удельный объем информации (сколько потребуется памяти, чтобы сохранить объекты, как объем зависит от количества объектов) - где данные занимают больший объем при прочих равных 


Для оценки удельного объёма информации сравним итоговые формулы объёма данных для реляционной и нереляционной моделей.

**Реляционная модель**

Общий объём:

$$
S_{sql}(T) = 42{,}192.192T + 72{,}900
$$

- Фото: **41 955.52T**
- Остальные данные: **236.672T**

---

**Нереляционная модель**

Общий объём:

$$
S_{nosql}(T) = 42{,}153.24T + 36{,}500
$$

- Фото: **41 943.04T**
- Остальные данные: **210.24T**

---

**Сравнение**

Основной вклад в объём в обеих моделях вносят изображения (~1MB на запись), поэтому рассмотрим различие «нефотографической» части данных:

- SQL: **236.672T**
- NoSQL: **210.24T**

Разница:

$$
236.672T - 210.24T = 26.432T
$$

---

### Вывод

При прочих равных условиях:

- **реляционная модель заняла больше памяти**,  
  так как хранит связи через внешние ключи и отдельные таблицы

- **нереляционная модель компактнее**,  
  за счёт вложенных структур (мы смогли положить точки предполагаемой траектории внутрь tasks и нам не пришлось создавать для этого дополнительную коллекцию со своими ключами)

Однако, может возникнуть ситуация, при которой увеличится объём метаданных, которые придётся дублировать в денормализованных схемах нереляционной модели для уменьшения количества join запросов.

---

## Сравнение по запросам и сложности

Ниже приведена таблица сравнения типовых юзкейсов. Для NoSQL и SQL выделены отдельные столбцы: сначала NoSQL запросы, затем SQL запросы, потом NoSQL сложность и SQL сложность.

| № | Юзкейс | NoSQL (запросы/коллекции) | SQL (запросы/таблицы) | NoSQL сложность | SQL сложность | Комментарий |
|---|--------|---------------------------|----------------------|-----------------|---------------|-------------|
| 1 | Список и фильтрация роботов | 1 запрос / 1 коллекция (robots) | 1 запрос / 1 таблица (robots) | O(log \|robots\|) | O(log \|robots\|) | Эквивалентно |
| 2 | Детали робота + логи | 2 запроса / 2 коллекции (robots, visual_logs) | 2 запроса / 2 таблицы (robots, photos) | O(log \|robots\|) + O(log \|visual_logs\|) | O(log \|robots\|) + O(log \|photos\|) | Эквивалентно|
| 3 | Назначение задачи группе роботов | 3 запроса / 2 коллекции (tasks, robots) | 3 запроса / 3 таблицы (tasks, robots, task_robots) | O(\|robots_group\|) | O(log \|robots\| + \|robots_group\|) | NoSQL проще: встроенный массив роботов в tasks, нет JOINов; SQL требует task_robots и join операции |
| 4 | Получение задачи и назначенных роботов | 1 запрос / 1 коллекция (tasks) | 1 запрос / 3 таблицы (tasks, task_robots, robots) | O(log \|tasks\|) | O(log \|tasks\| + R_task * log \|robots\|) | В SQL сложность растет с числом роботов R_task из-за JOINов |
| 5 | Получение всех задач группы с назначенными роботами | 1 запрос / 1 коллекция (tasks) | 1 запрос / 3 таблицы (tasks, task_robots, robots) | O(log \|tasks\| + \|tasks_group\|) | O(log \|tasks\| + \|task_robots_group\| · log \|robots\|) | SQL медленный из-за множественных JOINов |

**Ключевые различия**
- **SQL** часто требует JOINов для  что увеличивает сложность, **NoSQL** Избегает JOINов благодаря денормализации (Например, executionRobots в tasks).

### По сложности вставки данных:
**SQL проще для вставки новых данных:**
- Вставка робота: 1 INSERT в robots
- Вставка задачи: 1 INSERT в tasks + INSERT в task_robots
- Все связи управляются через внешние ключи автоматически

**NoSQL сложнее для обновлений из-за денормализации:**
- При добавлении робота в задачу нужно обновить массив executionRobots в документе задачи
- При изменении имени робота нужно обновить все задачи, где он числится
- Пример: обновление статуса робота требует обновления документов в tasks, где он в executionRobots

## Вывод

**Вывод**

В данной задаче лучше оказалась **NoSQL** модель, потому что данные естественно имеют вложенную структуру (задачи, маршруты, роботы) и часто читаются целиком. NoSQL позволяет хранить всё в одном документе, избегать JOIN-ов и выполнять меньше запросов, что даёт более высокую производительность. Кроме того, MongoDB позволяет хранить большие файлы (фотографии в высоком разрешении, или, например, видео) прямо в БД с помощью GridFS.
