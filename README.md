# DANTES Rental Management

A responsive, static demo for managing rental properties and tenant services.

## Pages

- `index.html` — landlord/property-owner dashboard.
- `admin.html` — tenant directory and property progress workspace.
- `tenant.html` — tenant-only portal for rent, receipts, requests, and messages.

## Run locally

Open `index.html` in a browser, or start the local preview server with `node preview-server.js` and visit `http://localhost:8000`.

Tenant, property, request, payment, and message demo data is saved in browser storage. Tenant sign-in currently checks the tenant's email only; this is not secure authentication and must not be used with real personal or payment information. A production version needs a server, authentication and authorization, a database, and a payment provider.
