# TableServe — Restaurant QR Ordering (Demo)

Original demo built for Pranjal. Scan table QR → menu → order → kitchen screen live → status → bill.

## Run (one command)
```bash
cd ~/workspace/restaurant-qr-system
python3 -m http.server 8765
```
Then open:
- Customer menu: http://localhost:8765/?table=7
- Kitchen display: http://localhost:8765/#kitchen
- Table QR codes: http://localhost:8765/#qr
- Demo data: http://localhost:8765/?table=7&demo=1

Open customer and kitchen in two tabs — orders sync live via localStorage + BroadcastChannel.

## Features
- 15-dish menu, categories, veg/non-veg markers, cart with quantities
- Place order with name + kitchen note; order appears on kitchen screen instantly
- Kitchen: New → Preparing → Ready → Served buttons
- Customer live status timeline + bill with 5% GST
- QR generator for Tables 1–12 (printable)

## Demo vs real
- Payment/UPI and WhatsApp bill buttons are labelled placeholders — not connected.
- Data lives in browser localStorage (same device/tabs). For real multi-device use, deploy + add a backend/database (e.g. Supabase/Firebase) and a payment gateway (Razorpay/UPI).
- QR images use api.qrserver.com (needs internet); set base URL to live domain after deploying.
