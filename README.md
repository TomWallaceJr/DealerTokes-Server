# Dealer Tokes — Legacy Server

By Thomas Wallace

> **Historical project (2021).** This repository contains the original API behind Dealer Tokes, the predecessor to DownCount. The original hosted API and demo are no longer maintained. Visit **[DownCount](https://downcount.app)** for the current product.

## About

The server backed a poker dealer income tracker with PostgreSQL storage for workdays, hours, downs, tokes, and notes. The accompanying client displayed a calendar for entering shifts and a statement page for calculating earnings.

- [Original Dealer Tokes client](https://github.com/TomWallaceJr/DealerTokes)

## Historical API documentation

These routes describe the original project, not the current DownCount API. The examples below are illustrative only and are not active login credentials.

| Method | Path | Original purpose |
| --- | --- | --- |
| POST | `/api/user` | Create a user |
| GET | `/api/workday/2` | Retrieve documented workdays |
| DELETE | `/api/workday/2` | Delete workdays for the specified user |
| DELETE | `/api/workday/2/date/2020-2-2` | Delete a workday for the specified date |
| POST | `/api/workday` | Enter a new workday |

Example workday request:

```json
{
  "hours": "4",
  "downs": "5",
  "tokes": "58",
  "notes": "Slow",
  "date": "2021-01-19",
  "user_id": 2
}
```

Example workday response:

```json
{
  "id": 14,
  "hours": "5",
  "downs": "4",
  "tokes": "58",
  "notes": "Slow",
  "date": "2021-02-04T00:00:00.000Z",
  "user_id": 2
}
```

See the [original client repository](https://github.com/TomWallaceJr/DealerTokes) for historical screenshots.
