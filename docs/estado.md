# Estado do projeto — One Motel

Atualizado em 03/12/2026. Atualize ao terminar cada etapa e no fim de cada sessão, no mesmo PR do
trabalho.

## Onde estamos agora

- Site do One Motel em Next.js 15 (App Router + TypeScript) com GSAP, migrado do site antigo.
- **A hospedagem mudou para a Cloudflare** em novembro (feito em outro computador). O projeto da
  Vercel (`one-motel-kappa.vercel.app`, conta `onemotel940-2123s-projects`) responde 402, porque a
  Vercel pede pagamento, e não é mais o site no ar.
- A configuração para a Cloudflare Pages (export estático no `next.config.ts`) está na branch
  `claude/site-deployment-aws-c6b6cd`, de 24/11, e **ainda não entrou na `main`**.
- A confirmar e anotar aqui: o domínio do site, o projeto na Cloudflare, de qual branch ele
  publica e como (pelo GitHub ou enviado de um computador).

## Ambientes

| Ambiente | Branch | Endereço | Observação |
|---|---|---|---|
| Produção (Cloudflare) | a confirmar | a confirmar | Export estático, da branch `claude/site-deployment-aws-c6b6cd` |
| Vercel (antigo) | `main` | https://one-motel-kappa.vercel.app | Fora do ar (402) |

## Feito

- 24/06: lançamento inicial em Next.js.
- 25/06: preços das suítes por bloco (SIJI, EGY, EVAC, ONE).
- Julho: correções e botão de confirmar no lugar do slide no celular (PR #1).
- 11/09: Google tag (gtag.js) (PR #2).
- 29/09: preços das suítes de 4 horas (PR #3).
- 24/11: export estático para a Cloudflare Pages (na branch, fora da `main`).

## Próximos passos

1. Anotar aqui como está a hospedagem na Cloudflare e levar a branch da Cloudflare para a `main`,
   para a `main` ser o que está no ar.
2. Decidir o que fazer com o projeto antigo na Vercel.

## Para continuar de outro computador

1. `git clone https://github.com/LP-PRO9/OneMotel`, `npm install` e `npm run dev`.
2. O repositório é **público**: nada de chave ou dado sensível no código.
3. Ao terminar: PR para a `main`, com este arquivo atualizado.
