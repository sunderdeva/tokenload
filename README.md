# tokenload
Giftcards Web3 para onboarding masivo vía ChatterPay
Perfecto. Te armo la estructura completa de un repositorio GitHub lista para presentar en el Ethereum Argentina Hackathon, con enfoque cripto–web3, integrable con ChatterPay, mostrando giftcards tokenizadas para onboarding masivo.

Esto incluye:

✅ Nombre del proyecto
✅ Descripción corta
✅ README completo estilo hackathon
✅ Arquitectura
✅ Estructura de carpetas
✅ Código base (starter)
✅ Diagramas (ASCII listos)
✅ Pitch técnico + “why it matters”

⸻

🚀 Nombre del proyecto

TokenLoad – Giftcards Web3 para onboarding masivo vía ChatterPay

(si querés, lo cambiamos)

⸻

📁 Estructura del repositorio

tokenload/
│
├── README.md
├── docs/
│   ├── architecture.md
│   ├── pitch.md
│   ├── flow-diagram.md
│   └── images/
│
├── backend/
│   ├── src/
│   │   ├── index.js
│   │   ├── redeem.js
│   │   ├── db.js
│   │   ├── codes.js
│   │   └── chatterpay.js
│   ├── package.json
│   └── README.md
│
├── smart-contract/
│   ├── contracts/
│   │   └── TokenLoad.sol
│   ├── test/
│   ├── hardhat.config.js
│   └── README.md
│
└── frontend/
    ├── demo/
    │   └── index.html
    └── README.md


⸻

📄 README.md (lista para pegar en GitHub)

🎁 TokenLoad – Giftcards Web3 para onboarding masivo vía ChatterPay

Hackathon ETH Argentina 2025

TokenLoad permite que cualquier persona acceda a criptoactivos sin conocimientos técnicos, simplemente canjeando una giftcard física o digital mediante un código enviado al bot de WhatsApp de ChatterPay.

Esto convierte cualquier tienda, kiosco o supermercado en un onboarding hub a Web3, replicando el modelo de tarjetas de Netflix/PlayStation pero para cripto.

⸻

✨ ¿Qué resuelve?

La adopción masiva de crypto sigue teniendo tres barreras:
	1.	Fricción técnica (wallets, private keys, bridges)
	2.	Falta de confianza (nuevo usuario)
	3.	On-ramp limitado (sin tarjetas, sin bancos)

TokenLoad lo simplifica todo:

“Comprá una tarjeta → enviá un código por WhatsApp → recibí cripto”.

⸻

🚀 ¿Cómo funciona?

1. El usuario compra una giftcard (física/digital)

Por ejemplo:
	•	BTC $10
	•	USDT $25
	•	Solana $50

Cada tarjeta tiene un código único sellado.

2. El usuario envía el código al bot de ChatterPay

Ejemplo:

“CARGAR 9AF8-33KD-PQ18”

3. ChatterPay llama a nuestra API /redeem

Nos envía:

{
  "code": "9AF8-33KD-PQ18",
  "wallet": "0xUserWallet..."
}

4. Validamos el código y acreditamos cripto

Usamos account abstraction en Scroll o cualquier L2 compatible.

5. El usuario recibe la cripto instantáneamente

⸻

🧱 Arquitectura

User 
  → WhatsApp 
    → ChatterPay Bot 
      → TokenLoad API 
        → DB codes 
          → Treasury Wallet (AA)
            → Send crypto to user

Más en docs/architecture.md.

⸻

🛠 Stack
	•	Backend: Node.js, Express
	•	DB: Postgres / SQLite
	•	Blockchain: Scroll o Base
	•	Smart Contract (opcional): ERC-20 vault
	•	Integration: ChatterPay partner API
	•	Frontend: Landing + demo

⸻

🔐 Seguridad
	•	Códigos hashed (bcrypt)
	•	One-time-use
	•	Rate limiting
	•	Firma de solicitudes desde ChatterPay
	•	Auditoría del contrato

⸻

📦 Instalación (backend)

cd backend
npm install
npm start


⸻

📤 Endpoint principal

POST /redeem

{
  "code": "9AF8-33KD-PQ18",
  "wallet": "0x123..."
}

Respuestas:

200 OK

{
  "success": true,
  "amount": "25 USDT"
}

400

{
  "error": "Code already used"
}


⸻

🧪 Testing

cd smart-contract
npx hardhat test


⸻

🎨 Demo visual

En docs/images podés subir:
	•	Mockups de giftcards
	•	QR “Canjeá vía WhatsApp”
	•	Ejemplo de integración técnica

Si querés, te genero mockups listos.

⸻

🏆 Equipo

(Tu nombre + equipo del hackathon)

⸻

📩 Contacto

Link a Discord/Telegram para conectar con mentores.

⸻

🧬 CÓDIGO BASE para el backend (incluido)

backend/src/index.js

import express from "express";
import redeem from "./redeem.js";

const app = express();
app.use(express.json());

app.post("/redeem", redeem);

app.listen(3000, () => {
  console.log("TokenLoad API running on port 3000");
});

backend/src/redeem.js

import db from "./db.js";
import { sendCrypto } from "./chatterpay.js";

export default async function (req, res) {
  const { code, wallet } = req.body;

  const entry = await db.getCode(code);

  if (!entry) return res.status(400).json({ error: "Invalid code" });
  if (entry.used) return res.status(400).json({ error: "Code already used" });

  await sendCrypto(wallet, entry.amount);
  await db.markUsed(code);

  res.json({
    success: true,
    amount: entry.amount
  });
}


⸻

🎤 Pitch para el hackathon (listo para presentar)

“TokenLoad convierte cualquier kiosco o supermercado en un portal a crypto.
Creamos giftcards físicas y digitales con códigos que se canjean por WhatsApp vía ChatterPay.
Sin bancos. Sin fricción. Sin educación previa.
Es Web3 comprensible para 40 millones de argentinos.”

⸻

💬 Si querés, ahora puedo:

✔ subirte este repo a tu GitHub
✔ generarte los mockups de giftcards estilo retail
✔ darte un logo y branding
✔ preparar un pitch de 1 minuto

¿Querés que te prepare el repositorio listo para copiar-pegar o querés que yo genere los archivos completos?
