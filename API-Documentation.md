
## API Documentation

> **Note:** Please read the API instructions carefully. It's your sole responsibility what you add by our API.

|                  |                                                              |
|------------------|--------------------------------------------------------------|
| **HTTP Method**  | POST                                                         |
| **Response format** | Json                                                       |
| **API URL**      | [https://smmpanel.ru/api/v1](https://smmpanel.ru/api/v1)    |
| **API Key**      |                                                              |

[Download PHP Code Examples](https://smmpanel.ru/example.txt)

---

Извините за пропуски. Я добавлю пропущенные части и сформирую их в формате Markdown:

---

## Place new Order

### Default

| Parameter | Description |
|-----------|-------------|
| key       | Your API key |
| action    | add         |
| service   | Service ID  |
| link      | Link to page|
| quantity  | Needed quantity|
| runs (optional)| Runs to deliver |
| interval (optional)| Interval in minutes |

**Example response:**

```json
{
  "status": "success",
  "order": 32
}
```

---

## Status Order

| Parameter | Description |
|-----------|-------------|
| key       | Your API key |
| action    | status      |
| order     | Order ID    |

**Example response:**

```json
{
  "order": "32",
  "status": "pending",
  "charge": "0.0360",
  "start_count": "0",
  "remains": "0"
}
```

---

## Multiple orders status

| Parameter | Description |
|-----------|-------------|
| key       | Your API key |
| action    | status      |
| orders    | Order IDs separated by comma (array data) |

**Example response:**

```json
{
  "12": {
      "order": "12",
      "status": "processing",
      "charge": "1.2600",
      "start_count": "0",
      "remains": "0"
  },
  "2": "Incorrect order ID",
  "13": {
      "order": "13",
      "status": "pending",
      "charge": "0.6300",
      "start_count": "0",
      "remains": "0"
  }
}
```

---

## Services Lists

| Parameter | Description |
|-----------|-------------|
| key       | Your API key |
| action    | services    |

**Example response:**

```json
[
  {
      "service": "5",
      "name": "Instagram Followers [15K] ",
      "category": "Instagram - Followers [Guaranteed\/Refill] - Less Drops \u2b50",
      "rate": "1.02",
      "min": "500",
      "max": "10000"
      "type": "default",
      "desc": "usernames",
      "dripfeed": 1
  },
]
```

---

## Balance

| Parameter | Description |
|-----------|-------------|
| key       | Your API key |
| action    | balance     |

**Example response:**

```json
{
  "status": "success",
  "balance": "0.03",
  "currency": "USD"
}
```
