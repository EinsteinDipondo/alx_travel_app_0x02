# Travel Booking App — Chapa Payment Integration

[![Django](https://img.shields.io/badge/Django-4.0+-green)](https://www.djangoproject.com/)
[![DRF](https://img.shields.io/badge/Django%20REST%20Framework-API-blue)](https://www.django-rest-framework.org/)
[![Postgres](https://img.shields.io/badge/PostgreSQL-ready-blue)](https://www.postgresql.org/)
[![Celery](https://img.shields.io/badge/Celery-asynchronous-orange)](https://docs.celeryproject.org/)
[![Chapa](https://img.shields.io/badge/Payment-Chapa-yellow)](https://chapa.co/)

A Django-based travel booking application with Chapa payment gateway integration to process secure online payments. Includes booking management, payment verification, webhook support, Celery-driven email notifications, and a RESTful API.

Table of contents
- Overview
- Features
- Tech stack
- Quick start
  - Installation
  - Configuration (.env)
  - Database setup
  - Run services
- API endpoints
- Payment flow
- Models (summary)
- Troubleshooting / Quick fixes
- Git commands
- Deployment
- Contributing
- Support & License

## Overview
This project demonstrates a travel booking backend with payment processing through the Chapa API. It supports initiating payments, verifying status, and handling webhooks. Background tasks (emails, notifications) are powered by Celery + Redis.

## Features
- Secure payments using Chapa
- Booking CRUD and management
- Payment lifecycle tracking (pending / success / failed)
- Webhook handling for asynchronous updates
- Email notifications via Celery
- RESTful API endpoints (DRF)
- Admin dashboard for management

## Tech stack
- Python & Django 4.x
- Django REST Framework
- PostgreSQL
- Celery + Redis
- Chapa Payment Gateway
- Docker / Docker Compose (optional)

## Quick start

### 1) Clone & install
```bash
git clone https://github.com/EinsteinDipondo/alx_travel_app_0x02.git
cd alx_travel_app_0x02
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
```

### 2) Configuration
Copy the example env and update credentials:
```bash
cp .env.example .env
# Edit .env with your credentials
```

Required variables (example):
```env
SECRET_KEY=your-django-secret-key
CHAPA_SECRET_KEY=CHAPA_TEST_your_key_here
DB_NAME=travel_db
DB_USER=travel_user
DB_PASSWORD=your-db-password
DB_HOST=localhost
DB_PORT=5432
EMAIL_HOST=smtp.gmail.com
EMAIL_PORT=587
EMAIL_HOST_USER=your-email@gmail.com
EMAIL_HOST_PASSWORD=your-app-password
REDIS_URL=redis://localhost:6379/0
```

### 3) Database setup
```bash
python manage.py migrate
python manage.py createsuperuser
```

### 4) Run services (local)
Open separate terminals:
- Terminal 1 — Redis
```bash
redis-server
```
- Terminal 2 — Celery worker
```bash
celery -A alx_travel_app worker --loglevel=info
```
- Terminal 3 — Django dev server
```bash
python manage.py runserver
```

Or with Docker:
```bash
docker-compose up --build
docker-compose exec web python manage.py migrate
```

## API Endpoints (summary)
Payments
- POST /api/payments/initiate/ — Start payment (returns checkout_url + tx_ref)
- GET  /api/payments/verify/{tx_ref}/ — Verify payment status
- POST /api/payments/webhook/ — Chapa webhook endpoint

Bookings
- GET  /api/bookings/ — List bookings
- POST /api/bookings/ — Create booking
- GET  /api/bookings/{id}/ — Retrieve
- PUT/PATCH /api/bookings/{id}/ — Update
- DELETE /api/bookings/{id}/ — Cancel/delete

Authentication: Token auth (or whichever auth you configure). Include Authorization: Token <token> header for protected endpoints.

## Payment flow
1. Create booking (server records booking in pending state).
Example:
```bash
curl -X POST http://localhost:8000/api/bookings/ \
  -H "Authorization: Token your-token" \
  -H "Content-Type: application/json" \
  -d '{"listing_id":"<listing-uuid>","check_in":"2024-01-15","check_out":"2024-01-20","total_price":1500}'
```
2. Initiate payment (the API calls Chapa and returns checkout URL + tx_ref).
```bash
curl -X POST http://localhost:8000/api/payments/initiate/ \
  -H "Authorization: Token your-token" \
  -H "Content-Type: application/json" \
  -d '{"booking_id":"<booking-uuid>","phone_number":"+251911234567"}'
```
3. Complete payment on Chapa checkout page (user is redirected back).
- Test card: 4242 4242 4242 4242
- Use any future expiry date and any 3-digit CVV for sandbox/test flows.
4. Verify payment (or rely on webhook)
```bash
curl -X GET http://localhost:8000/api/payments/verify/<tx_ref>/ \
  -H "Authorization: Token your-token"
```

## Models (summary)
Payment model (simplified)
```python
class Payment(models.Model):
    tx_ref = models.CharField(max_length=100, unique=True)
    booking = models.ForeignKey(Booking, on_delete=models.CASCADE)
    amount = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=20)  # pending / success / failed
    chapa_transaction_id = models.CharField(max_length=100, blank=True, null=True)
    checkout_url = models.URLField(blank=True, null=True)
    created_at = models.DateTimeField(auto_now_add=True)
```

Booking model (simplified)
```python
class Booking(models.Model):
    user = models.ForeignKey(User, on_delete=models.CASCADE)
    listing = models.ForeignKey(Listing, on_delete=models.CASCADE)
    check_in = models.DateField()
    check_out = models.DateField()
    total_price = models.DecimalField(max_digits=10, decimal_places=2)
    status = models.CharField(max_length=20)  # pending / confirmed / cancelled
    created_at = models.DateTimeField(auto_now_add=True)
```

## Troubleshooting / Quick fixes
- CHAPA_SECRET_KEY not found:
  - Ensure `.env` exists and SECRET_KEY / CHAPA_SECRET_KEY are set.
  - Restart server after env changes.
- Celery not sending emails:
  - Test Redis connectivity: `redis-cli ping` -> PONG
  - Check Celery worker logs for errors
  - Verify email credentials / app-specific password
- Device or resource busy when deleting project:
```bash
deactivate
cd ..
rm -rf project_name
```
- Common DB issues:
  - Ensure PostgreSQL running and credentials in .env match.

## Useful git commands
```bash
# Remove file from git but keep locally
git rm --cached filename.py

# Delete folder from git and local
git rm -r folder_name/

# Check status
git status
```

## Deployment
Heroku
```bash
heroku config:set CHAPA_SECRET_KEY="your-key"
heroku config:set SECRET_KEY="your-key"
git push heroku main
```

Docker
```bash
docker-compose up --build -d
docker-compose exec web python manage.py migrate
```

## Contributing
Contributions welcome! Please:
1. Fork the repo
2. Create a feature branch (git checkout -b feature/your-feature)
3. Commit your changes and push
4. Open a pull request describing the changes and why

Please keep commits small and tests passing.

## Support
Report issues in the repository's Issues tab. Include:
- Detailed steps to reproduce
- Relevant logs / errors
- Environment (.env values redacted)

## License
Specify license here (e.g. MIT). Update LICENSE file accordingly.

## Contact
Maintainer: EinsteinDipondo  
Project: alx_travel_app_0x02
