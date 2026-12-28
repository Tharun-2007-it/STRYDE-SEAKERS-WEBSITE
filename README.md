# STRYDE

Sneaker store: static frontend (GitHub Pages) + Supabase backend (Postgres, login, API).

## Set up
1. Create a project at supabase.com.
2. SQL Editor: run `supabase/schema.sql`, then `supabase/seed.sql`.
3. Authentication > Users > Add user (your email and a strong password).
4. SQL Editor: `insert into admins select id from auth.users where email='YOU@EXAMPLE.COM';`
5. Put the Project URL and anon/publishable key in `js/config.js`.
6. Upload everything to a GitHub repo. Settings > Pages > Deploy from branch > main / root.

Store: `https://USERNAME.github.io/REPO/` · Admin: add `admin.html`.

With `config.js` empty, the store runs in demo mode and admin is disabled.

## Limits
- Demo payments only. No real money is taken.
- Customer accounts are still browser-only.
- Promo codes and delivery fee are set in `js/app.js` and `place_order` in `schema.sql`.
- No rate limiting on orders: a bot could place fake ones and drain stock.
