# Deep Fare Finder — MVP (Mocked)

MVP do *meta flight search engine* com **Next.js (App Router)** + **Tailwind CSS** e uma rota **/api/search** mockada.

## Rodar localmente

```bash
pnpm i # ou npm i / yarn
pnpm dev # ou npm run dev
# abra http://localhost:3000
```

## O que está incluso
- UI mobile-first com Tailwind
- Formulário de busca (múltiplos IATA via vírgula)
- Resultados com **Mais Barato**, **Mais Rápido**, **Melhor Custo-Benefício**
- Botão **Comprar** (link mock)
- Latência/sources em meta
- Código tipado (TS) e organizado (app/components/lib)

> Substitua a rota `app/api/search/route.ts` por chamadas reais ao seu **Orchestrator**/GDS/OTAs quando as chaves estiverem ativas.
