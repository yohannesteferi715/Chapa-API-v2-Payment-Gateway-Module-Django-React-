# Chapa API v2 Payment Gateway Module (Django + React)

A production-ready, pluggable **Chapa API v2 Hosted Checkout & Payment Verification Module** built for **Django 5 / Django REST Framework** backends and **React 18 + TypeScript + Redux Toolkit (RTK Query) + Tailwind CSS** frontends. Engineered with server-authoritative **ETB** verification, integer cents math, PostgreSQL row-level locking, and HMAC-SHA256 webhook replay protection.

> Full architectural walkthrough, webhook sequence diagrams, and test-mode simulation details are included in [`docs/CHAPA_INTEGRATION.md`](docs/CHAPA_INTEGRATION.md).

---

## Key Capabilities

- **Chapa API v2 Hosted Checkout (`ChapaService`)**:
  - Initializes hosted payment sessions supporting **Telebirr**, **CBE Birr**, **Awash Birr**, and **Visa / Mastercard**.
  - Converts amounts using exact `Decimal` integer cents (`ETB 100.00` -> `10000`).
  - Auto-generates compliant <= 20-character unique merchant references (`YP` + `YYMMDD` + 10-character hex).
- **Authoritative Transactional Lifecycle (`PaymentOrchestrator`)**:
  - Uses PostgreSQL `SELECT FOR UPDATE` locks to prevent concurrent double-settlement or race conditions between browser return redirects and asynchronous Chapa webhooks.
  - Strictly enforces server-side verification of transaction status, amount, and **ETB** currency before marking any order as paid.
  - Prevents out-of-order late failure webhooks from downgrading already paid orders.
- **HMAC-SHA256 Webhook Security & Audit Log (`WebhookDelivery`)**:
  - Verifies incoming `X-Chapa-Signature` headers using constant-time `hmac.compare_digest` over raw request bytes.
  - Records raw SHA-256 payload hashes for idempotency and audit inspection.
- **Ready-Made Checkout & Receipt UI (`frontend/src/`)**:
  - Responsive [`PaymentMethodSelector.tsx`](frontend/src/components/checkout/PaymentMethodSelector.tsx) for Chapa Gateway vs Cash on Delivery with built-in test-mode hints.
  - Automated polling, verified ETB receipt rendering, pending status refresh, and one-click payment retry inside [`PaymentReturnPage.tsx`](frontend/src/pages/PaymentReturnPage.tsx).

---

## Module Architecture

```
yoshop-payment-gateway/
├── .env.example
├── .gitignore
├── docs/
│   └── CHAPA_INTEGRATION.md                      # Deep-dive integration & security manual
├── backend/
│   ├── requirements.txt
│   └── payments/
│       ├── admin.py
│       ├── apps.py
│       ├── exceptions.py                         # Typed Chapa API, config, validation & mismatch errors
│       ├── models.py                             # Payment & WebhookDelivery models
│       ├── migrations/
│       │   └── 0001_initial.py
│       ├── services/
│       │   ├── chapa.py                          # Chapa API v2 HTTP & HMAC-SHA256 client
│       │   └── payment_orchestrator.py           # Idempotent initialize, verify & webhook processing
│       ├── api/
│       │   ├── serializers.py
│       │   ├── urls.py
│       │   └── views.py
│       └── tests/
│           ├── test_chapa_service.py
│           ├── test_payment_api.py
│           └── test_webhook.py
└── frontend/
    └── src/
        ├── components/checkout/
        │   └── PaymentMethodSelector.tsx
        ├── pages/
        │   ├── PaymentReturnPage.tsx
        │   └── __tests__/PaymentReturnPage.test.tsx
        ├── services/
        │   └── paymentsApi.ts
        └── types/
            └── payments.ts
```

---

## Backend Integration Guide (Django 5 + DRF)

### 1. Install Dependencies
```bash
pip install -r backend/requirements.txt
```

### 2. Mount the Django App
Place `backend/payments/` into your project's app namespace (default `project_apps/payments` as declared in `apps.py`, or update `project_apps.payments` imports if mounting directly as `payments`) and register it in `INSTALLED_APPS`:

```python
INSTALLED_APPS = [
    # ...
    "rest_framework",
    "project_apps.orders",
    "project_apps.payments",
]
```

Run migrations:
```bash
python manage.py migrate
```

### 3. Wire URL Endpoints
Include the payment router in your project's `urls.py`:

```python
from django.urls import include, path

urlpatterns = [
    path("api/payments/", include("project_apps.payments.api.urls")),
]
```

#### Exposed API Endpoints

| Method | Path | Auth | Purpose |
| :--- | :--- | :--- | :--- |
| `POST` | `/api/payments/initialize/` | Authenticated (`IsAuthenticated`) | Creates a Chapa checkout session for an eligible order and returns `checkout_url` |
| `GET` | `/api/payments/<uuid>/status/` | Authenticated (`IsAuthenticated`) | Returns stored payment status (pass `?verify=true` to force server verification) |
| `GET` | `/api/payments/by-reference/<merchant_reference>/` | Authenticated (`IsAuthenticated`) | Customer return-URL lookup with automatic server-side verification |
| `POST` | `/api/payments/<uuid>/verify/` | Authenticated (`IsAuthenticated`) | Explicitly triggers Chapa gateway verification |
| `POST` | `/api/payments/chapa/webhook/` | Public (`HMAC-SHA256` signed) | Chapa asynchronous webhook receiver |

### 4. Host Order Contract Required
Wire these interfaces in your host `orders` app (see `backend/payments/models.py` and `backend/payments/services/payment_orchestrator.py`):
- **`orders.Order` model**: Referenced by `Payment.order = ForeignKey("orders.Order", ...)` with customer ownership check (`user`), `total`, `currency`, `status`, and `payment_status`.
- **Settlement hook**: `project_apps.orders.services.record_verified_payment_result` called inside an atomic transaction when a payment is verified as succeeded or failed/cancelled.

### 5. Configure Environment Variables
Copy `.env.example` into your project `.env`:
- `CHAPA_SECRET_KEY` & `CHAPA_PUBLIC_KEY` (Test `CHASECK_TEST-*` / Live credentials)
- `CHAPA_ENCRYPTION_KEY` & `CHAPA_WEBHOOK_SECRET`
- `CHAPA_BASE_URL` (`https://api.chapa.global`) & `CHAPA_ENVIRONMENT` (`test` or `live`)
- `CHAPA_RETURN_URL` (e.g. `http://localhost:3000/payment/return`) & `CHAPA_WEBHOOK_URL`

---

## Frontend Integration Guide (React + RTK Query)

1. **Copy `frontend/src/`** files (`components/checkout/PaymentMethodSelector.tsx`, `pages/PaymentReturnPage.tsx`, `services/paymentsApi.ts`, `types/payments.ts`, and tests) into your React app using the `@/` path alias.
2. **Verify Host Exports**:
   - `@/services/baseApi`: RTK Query API instance configured with `'Payment'` and `'Order'` tag types.
   - UI components: `@/components/ui/{Badge,Button,Card,LoadingSpinner}`.
   - Currency formatter: `@/utils/currency` exporting `formatCurrency`.
3. **Mount Return Routes**:
   Point `/payment/return` (and optionally `/payment/success`, `/payment/failed`, `/payment/pending`, `/payment/cancelled`) in React Router to `<PaymentReturnPage />`, and drop `<PaymentMethodSelector />` into your checkout form.

---

## Testing

- **Backend**: Run `python manage.py test payments` (or `project_apps.payments`) to execute [`test_chapa_service.py`](backend/payments/tests/test_chapa_service.py), [`test_payment_api.py`](backend/payments/tests/test_payment_api.py), and [`test_webhook.py`](backend/payments/tests/test_webhook.py) covering decimal-to-cents math, amount/currency mismatch rejections, and HMAC signature validation.
- **Frontend**: Run `vitest run` on [`PaymentReturnPage.test.tsx`](frontend/src/pages/__tests__/PaymentReturnPage.test.tsx) to verify return URL polling, ETB receipt rendering, failure retry states, and missing-reference fallbacks.
