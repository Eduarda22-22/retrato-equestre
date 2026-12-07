# Retrato Equestre — site

Site estático (HTML + JS puro, sem build) da pesquisa de descoberta do mercado equestre (AgrOr7).
Pronto para publicar no **Cloudflare Pages** no endereço gratuito `*.pages.dev`, sem domínio próprio e sem backend.

## Arquivos
- `index.html` — a experiência completa (landing, 8 momentos, 24 perguntas, ramificação, Retrato). Lógica da Etapa 4 preservada.
- `config.js` — onde você cola o endpoint do Formspree.
- `hero-qm.jpg`, `logo-mark.png` — imagens locais (sem hotlinking).

> Não é React/Vite de propósito: o app já era um estático funcional. Mantê-lo assim preserva a pesquisa, dispensa build e publica direto no Cloudflare Pages.

---

## 1. Receber as respostas por e-mail (Formspree)

1. Crie uma conta em https://formspree.io/ (plano gratuito serve ao piloto).
2. Crie um **form** chamado "Retrato Equestre".
3. Em **Settings → Notifications**, confirme o e-mail da empresa que vai **receber** as participações (não use o e-mail do participante). Confirme o e-mail de destino se o Formspree pedir.
4. Copie o **endpoint** do form (algo como `https://formspree.io/f/abcdwxyz`).
5. Cole em `config.js`:
   ```js
   window.RETRATO_CONFIG = { formspree: "https://formspree.io/f/abcdwxyz" };
   ```
6. Publique de novo (ou reenvie o arquivo). Pronto: cada participante que concluir gera **uma** submissão com todas as respostas.

**Como chega o e-mail:** assunto `[Retrato Equestre] Nova participação — {perfil} — {data}`; corpo com identificador, data, perfil, escala, estado, caminho, as perguntas Q1–Q24 respondidas (texto e alternativas por extenso), um `JSON consolidado` para análise, e os dados de contato **apenas se** o participante autorizou. Honeypot `_gotcha` ativo contra spam.

**Limites do plano gratuito (confira em https://formspree.io/plans):** ~50 submissões/mês, até 2 e-mails de notificação, painel mostra ~30 dias. O e-mail é o canal principal desta fase — não é banco analítico. Acima disso, avaliar upgrade ou migrar para um backend próprio.

---

## 2. Publicar no Cloudflare Pages (endereço gratuito, sem domínio)

Documentação: https://developers.cloudflare.com/pages/

**Recomendado — Integração Git** (facilita atualizações automáticas; é o que você pediu):
1. Suba esta pasta a um repositório GitHub.
2. Cloudflare Dashboard → **Workers & Pages → Create → Pages → Connect to Git**.
3. Escolha o repositório. Em build: **Framework preset = None**, **Build command = (vazio)**, **Build output directory = `/`** (ou a pasta `site` se o repo tiver mais coisas).
4. Deploy. O site sai em `https://<nome>.pages.dev`.

**Alternativa — Direct Upload** (mais simples, sem repo): https://developers.cloudflare.com/pages/get-started/direct-upload/
- Create → Pages → **Upload assets** → arraste esta pasta.
- ⚠️ Atenção (documentado pela Cloudflare): um projeto criado por **Direct Upload NÃO pode depois ser convertido em projeto Git-integrado**. Como você quer atualizações automáticas, prefira a **Integração Git**.

---

## 3. Privacidade (LGPD)
Participação voluntária; propósito exposto na 1ª tela; consentimento de pesquisa separado do de contato; contato opcional; sem CPF/documentos; sem prontuário/dados sanitários dos animais; sem venda de dados. O e-mail só inclui telefone/e-mail do participante quando ele autorizou o contato. O armazenamento intermediário é do Formspree (ver a política deles); não há banco próprio nem mecanismo de exclusão nesta fase — descreva isso com honestidade a quem perguntar.
