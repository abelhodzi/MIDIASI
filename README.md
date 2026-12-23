# MIDIASI – Buying & Selling

A responsive Ghanaian classified marketplace starter inspired by common online marketplace workflows.

## Included
- Responsive public marketplace, search, categories, product cards and details
- Buyer/seller registration and login
- Seller advert submission with multiple image uploads and moderation queue
- Buyer-to-seller messaging, favourites, reviews and reports API foundations
- Administrator overview, advert approval/rejection and user listing
- Your supplied MIDIASI logo and navy/orange/turquoise branding

## Run locally
1. Install Node.js 18 or later.
2. Extract this ZIP and open the project folder in a terminal.
3. Run `npm install`.
4. Copy `.env.example` to `.env`, set a strong `JWT_SECRET` and `ADMIN_PASSWORD`.
5. Run `npm start` and visit `http://localhost:3000`.

Default local admin email is `admin@midiasi.com`; set your own password in `.env` before first run. The first start seeds the admin account in `data.json`.

## Important production notes
This is a working starter, not yet a production-scale marketplace. It stores records in a local JSON file and uploaded images in `public/uploads`. For Vercel/serverless or multi-instance deployment, replace this with a persistent database (e.g. PostgreSQL/Supabase) and object storage (e.g. S3/Cloudinary). Configure HTTPS, email/phone verification, password reset, moderation policies, backups, rate limiting, audit logs and privacy/terms pages before public launch. Payments are intentionally not enabled; buyer and seller agree on payment/delivery directly until a Ghana-supported payment provider is configured.

Demo product cards appear when there are no approved listings; demo cards are illustrative and are not saved to the database.


## Vercel hotfix note
This package includes a Vercel serverless entry point and avoids writing to the read-only deployment directory. It uses `/tmp` for JSON and uploads on Vercel only to prevent the function invocation crash. **Vercel `/tmp` is temporary and instance-local**: accounts, adverts and images are not durable and may disappear or be unavailable after a cold start/redeployment. Do not launch publicly with this temporary storage. Configure a persistent database and object storage (recommended: Supabase) before real use.
