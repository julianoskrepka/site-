# site-

// Projeto completo Next.js + Tailwind para deploy no Vercel
// Estrutura de pastas e arquivos incluídos abaixo.

// ------------------------------
// package.json
// ------------------------------
{
  "name": "landing-juliano",
  "version": "1.0.0",
  "private": true,
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "14.1.0",
    "react": "18.2.0",
    "react-dom": "18.2.0"
  },
  "devDependencies": {
    "autoprefixer": "^10.4.0",
    "postcss": "^8.4.0",
    "tailwindcss": "^3.4.0"
  }
}

// ------------------------------
// tailwind.config.js
// ------------------------------
module.exports = {
  content: [
    "./app/**/*.{js,jsx}",
    "./components/**/*.{js,jsx}"
  ],
  theme: {
    extend: {},
  },
  plugins: [],
};

// ------------------------------
// postcss.config.js
// ------------------------------
module.exports = {
  plugins: {
    tailwindcss: {},
    autoprefixer: {},
  },
};

// ------------------------------
// app/globals.css
// ------------------------------
@tailwind base;
@tailwind components;
@tailwind utilities;

body {
  background: #000;
  color: #fff;
}

// ------------------------------
// app/layout.jsx
// ------------------------------
export const metadata = {
  title: "Juliano - Criador de Conteúdo Web3",
  description: "Landing page profissional para presença no X e consultoria Web3.",
};

export default function RootLayout({ children }) {
  return (
    <html lang="pt-br">
      <body>{children}</body>
    </html>
  );
}

// ------------------------------
// app/page.jsx
// ------------------------------
export default function LandingPage() {
  return (
    <main className="min-h-screen bg-black text-white flex flex-col items-center px-6 py-16">
      <section className="max-w-3xl text-center space-y-6">
        <h1 className="text-5xl font-bold">Juliano — Criador de Conteúdo Web3</h1>
        <p className="text-lg opacity-80">
          Insights diários sobre Web3, NFTs, Solana e criação de comunidades. Conteúdo direto, prático e voltado para quem quer crescer no X.
        </p>
        <a
          href="https://x.com/jjordinals"
          target="_blank"
          className="mt-4 inline-block bg-white text-black font-semibold px-6 py-3 rounded-2xl shadow-lg hover:opacity-90 transition"
        >
          Seguir no X
        </a>
      </section>

      <section className="max-w-4xl mt-20 grid md:grid-cols-3 gap-8 w-full">
        <div className="bg-neutral-900 p-6 rounded-2xl shadow">
          <h2 className="text-xl font-semibold mb-2">Web3 Simplificada</h2>
          <p className="opacity-80">Explico conceitos complexos de forma clara para ajudar iniciantes e builders.</p>
        </div>
        <div className="bg-neutral-900 p-6 rounded-2xl shadow">
          <h2 className="text-xl font-semibold mb-2">Comunidades & Networking</h2>
          <p className="opacity-80">Conteúdo focado em crescimento, engajamento e criação de relações na Solana.</p>
        </div>
        <div className="bg-neutral-900 p-6 rounded-2xl shadow">
          <h2 className="text-xl font-semibold mb-2">Tendências & Airdrops</h2>
          <p className="opacity-80">Cobertura dos principais projetos e oportunidades do ecossistema.</p>
        </div>
      </section>

      <section className="max-w-3xl text-center mt-24 space-y-4">
        <h2 className="text-3xl font-bold">Consultoria Web3</h2>
        <p className="opacity-80">
          Acompanhamento de 6 meses para quem quer aprender criptomoedas do zero ao avançado: compra, venda, segurança, uso de carteiras e estratégias.
        </p>
        <a
          href="mailto:contato@juliano.com"
          className="inline-block mt-4 bg-white text-black font-semibold px-6 py-3 rounded-2xl shadow-lg hover:opacity-90 transition"
        >
          Quero saber mais
        </a>
      </section>

      <footer className="mt-24 opacity-60 text-sm">© 2025 Juliano — Todos os direitos reservados</footer>
    </main>
  );
}

