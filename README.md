# Al Areen Market
Next.js storefront with Three.js procedural fruit models and particles, GSAP scroll and magnetic cursor effects, bilingual catalogue, cart and optional AI assistant.

## Run locally (Node.js 20+)
1. npm install
2. Copy .env.example to .env.local (optional).
3. npm run dev
4. Open http://localhost:3000

Set NEXT_PUBLIC_WHATSAPP to the business international phone number (digits only). Set OPENAI_API_KEY on the server to enable real AI; otherwise local catalogue suggestions are used. Never commit the key. Prices and emoji product illustrations are demo content. Cart is local; checkout sends a message or copies the order, not a confirmed transaction. No payment, stock, ERP, account or order database integration. Add authentication/rate limiting to the AI endpoint before public deployment. Deploy to a Next.js-capable host such as Vercel; GitHub Pages alone cannot run the server API. Run npm run build to verify production compilation.
