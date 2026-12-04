# Pet Me — Documentação legal e páginas públicas

Repositório **público** com políticas e páginas estáticas do app **Pet Me**.

> **Este repo não contém código do app.** O app está em [`dccouto/pet-me`](https://github.com/dccouto/pet-me).

## Propósito

- Política de Privacidade e Termos de Uso em **PT-BR** e **EN** (toggle nas páginas)
- Páginas estáticas para a **Play Store** e para os links do app (Meu Plano)
- Hospedagem via **GitHub Pages**

## Conteúdo

| Caminho | Descrição |
|---------|-----------|
| [`privacy/index.html`](privacy/index.html) | Política de Privacidade (LGPD) |
| [`terms/index.html`](terms/index.html) | Termos de Uso |
| [`index.html`](index.html) | Página inicial com links |

## URLs (após Pages em `main`)

O nome do repositório é **`pet-me-docs`** (com “s”). As URLs públicas serão:

- `https://dccouto.github.io/pet-me-docs/`
- `https://dccouto.github.io/pet-me-docs/privacy/`
- `https://dccouto.github.io/pet-me-docs/terms/`

> **Alinhamento com o app:** em `dccouto/pet-me`, as constantes `kPrivacyPolicyUrl` / `kTermsOfUseUrl` ainda apontam para `…/pet-me-doc/…` (sem “s”). Atualize-as para `pet-me-docs` após o deploy (ou renomeie este repo para `pet-me-doc` e reative o Pages).

## Como publicar (GitHub Pages)

1. Merge deste conteúdo em `main`
2. No GitHub: **Settings → Pages**
3. Source: **Deploy from a branch**
4. Branch: `main` / pasta `/ (root)`

O token do Cursor App **não** consegue criar o site Pages via API (403); a ativação é manual na UI.

## Contexto do app (resumo)

- Android Flutter **offline-first**
- **Sem backend próprio** e sem conta obrigatória
- Dados no dispositivo; backup Premium criptografado local (senha)
- Monetização: **AdMob** (free) + **RevenueCat** / Google Play Billing (Premium)
- Contato legal: Diego Couto (`dccouto`) · `dccouto0107@gmail.com`

## Manutenção

Atualize as páginas HTML quando mudar coleta de dados, parceiros de ads/billing ou funcionalidades que afetem privacidade. Mantenha a data de “última atualização” em cada página.

`app-ads.txt` fica de fora até existir **publisher ID AdMob de produção** (hoje o app ainda usa IDs de teste Google).
