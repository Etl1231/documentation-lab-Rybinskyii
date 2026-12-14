
Огляд технічного API (API Overview) — EventFlow

Базовий URL: `https://api.eventflow.example.com/v1`  
Формат обміну даними: `JSON` (`Content-Type: application/json`)

1. Отримання списку всіх подій

Метод та шлях: `GET /events`
Опис: Повертає перелік усіх активних подій, доступних для реєстрації.

Приклад запиту:
http
GET /v1/events HTTP/1.1
Host: api.eventflow.example.com

{
  "status": "success",
  "count": 2,
  "data": [
    {
      "id": 101,
      "title": "TechStart Kyiv Meetup",
      "date": "2026-12-20T15:00:00Z",
      "location": "Київ",
      "seatsAvailable": 18
    },
    {
      "id": 102,
      "title": "Design & UI Workshop",
      "date": "2026-12-24T17:30:00Z",
      "location": "Онлайн",
      "seatsAvailable": 45
    }
  ]
}

{
  "title": "Студентський хакатон 2026",
  "date": "2026-12-28T10:00:00Z",
  "location": "Київ, корпус 18",
  "maxSeats": 50
}

{
  "status": "created",
  "eventId": 103,
  "message": "Подію успішно створено",
  "registrationUrl": "[https://eventflow.example.com/events/103](https://eventflow.example.com/events/103)"
}

{
  "fullName": "Максим Рибінський",
  "email": "max.rybinskyi@example.com"
}

{
  "status": "registered",
  "ticketCode": "EVF-103-8841",
  "seatsRemaining": 49
}

