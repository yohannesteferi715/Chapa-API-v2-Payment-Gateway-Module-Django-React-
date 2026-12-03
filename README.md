# YoShop Chapa Payment Gateway Module

Extracted standalone **Option B** module repository containing the **Chapa API v2** payment backend (`backend/payments/`), integration guide (`docs/CHAPA_INTEGRATION.md`), and **React + TypeScript + RTK Query** payment UI (`frontend/src/`) from the YoShop E-Commerce Platform.

> Note: This repository is a clean extracted module package meant to be integrated into a Django REST + React/Redux host application. Copying into this repository had zero effect on the original e-commerce repository.

---

## Repository Structure

```
yoshop-payment-gateway/
├── .env.example
├── .gitignore
├── README.md
├── docs/
│   └── CHAPA_INTEGRATION.md                      # Detailed Chapa API v2 architecture & webhook guide
├── backend/
│   ├── requirements.txt
│   └── payments/
│       ├── admin.py
│       ├── apps.py
│       ├── exceptions.py                         # Typed Chapa & payment exception hierarchy
│       ├── models.py                             # Payment & WebhookDelivery models (ETB, YP* refs)
│       ├── migrations/
│       │   └── 0001_initial.py
│       ├── services/
│       │   ├── chapa.py                          # Chapa API v2 client, cents conversion, HMAC validation
│       │   └── payment_orchestrator.py           # Transactional lifecycle lock, idempotency & order sync
│       ├── api/
│       │   ├── serializers.py
│       │   ├── urls.py                           # /initialize/, /<uuid>/status/, /by-reference/, /verify/, /chapa/webhook/
│       │   └── views.py
│       └── tests/
│           ├── test_chapa_service.py
│           ├── test_payment_api.py
│           └── test_webhook.py
└── frontend/
    └── src/
        ├── components/checkout/
        │   └── PaymentMethodSelector.tsx         # Chapa (Telebirr, CBE Birr, Awash Birr, Card) vs COD selector
        ├── pages/
        │   ├── PaymentReturnPage.tsx             # Return URL polling & verified ETB receipt / retry view
        │   └── __tests__/PaymentReturnPage.test.tsx
        ├── services/
        │   └── paymentsApi.ts                    # RTK Query endpoints injected into baseApi
        └── types/
            └── payments.ts                       # Payment TypeScript interfaces
```

---

## Capabilities

- **Chapa API v2 Hosted Checkout**: Initializes checkout sessions using integer cents conversion via `Decimal` (`ETB`), auto-generating <= 20-char merchant references (`YP` + `YYMMDD` + random hex).
- **Authoritative Server Verification**: Verifies amounts and ETB currency match against server records before marking payments `SUCCESS`.
- **HMAC-SHA256 Webhook Handling & Replay Guard**: Validates `X-Chapa-Signature` with constant-time comparison (`hmac.compare_digest`), stores `WebhookDelivery` audit logs keyed by SHA256 payload hash, and ignores late failure events for already settled orders.
- **Responsive Return & Payment Selection UI**: Adaptive `PaymentMethodSelector` and `PaymentReturnPage` with live polling, error retry, and `formatCurrency` (`ETB`) formatting.

---

## Host Application Integration Notes

Because these files were extracted directly from the host monorepo (`Ecommerce_project`), wire the following host interfaces when dropping them into a target project:

### Backend (Django 5 + DRF + PostgreSQL)
1. **App path / imports**: Internally the modules import `project_apps.payments.*` (see `backend/payments/apps.py`). Place `payments` under `project_apps/payments/` in a matching layout, or update `project_apps.payments` imports to `payments`.
2. **Host order dependencies**:
   - `backend/payments/models.py` links `order = models.ForeignKey("orders.Order", ...)` and `user = models.ForeignKey(settings.AUTH_USER_MODEL, ...)`.
   - `backend/payments/services/payment_orchestrator.py` imports `project_apps.orders.models.Order` and `project_apps.orders.services.record_verified_payment_result`.
3. **URL Routing**: Mount `api.urls` at `/api/payments/`.

### Frontend (React 18 + TypeScript + Redux Toolkit + Tailwind CSS)
`services/paymentsApi.ts`, `PaymentMethodSelector.tsx`, and `PaymentReturnPage.tsx` expect these host exports via the `@/` alias:
- `@/services/baseApi` (`baseApi` with `Payment` and `Order` cache tag types)
- `@/components/ui/{Badge,Button,Card,LoadingSpinner}`
- `@/utils/currency` (`formatCurrency`)

---

## Environment Variables

See [`.env.example`](.env.example) for `CHAPA_SECRET_KEY`, `CHAPA_PUBLIC_KEY`, `CHAPA_ENCRYPTION_KEY`, `CHAPA_WEBHOOK_SECRET`, `CHAPA_BASE_URL`, `CHAPA_ENVIRONMENT`, `CHAPA_WEBHOOK_URL`, and `CHAPA_RETURN_URL`.
