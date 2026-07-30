# Orçamento Rápido

Gerador de orçamentos em PDF para freelancers. Site estático (HTML/CSS/JS puro),
sem backend, sem build step. Roda em qualquer hospedagem estática grátis.

## Estrutura

```
orcamento-rapido/
├── index.html   ← o site inteiro (formulário + preview + PDF)
└── README.md
```

## 1. Subir para o GitHub

```bash
cd orcamento-rapido
git init
git add .
git commit -m "primeira versão"
gh repo create orcamento-rapido --public --source=. --push
```

Se não tiver o `gh` (GitHub CLI) instalado: crie um repositório vazio em
github.com/new chamado `orcamento-rapido`, depois:

```bash
git remote add origin https://github.com/SEU_USUARIO/orcamento-rapido.git
git branch -M main
git push -u origin main
```

## 2. Conectar ao Vercel (deploy automático)

1. Entra em vercel.com → "Add New Project"
2. Importa o repositório `orcamento-rapido` do GitHub
3. Não precisa configurar nada (é HTML estático) → clica em "Deploy"
4. Pronto: a partir de agora, **todo `git push` para o `main` publica sozinho**,
   sem precisar mexer no Vercel de novo.

## 3. Configurar o Stripe (pagamento de R$1 / $1)

1. Cria uma conta grátis em stripe.com
2. Vai em **Payment Links** → cria um novo link, valor R$1 (ou $1)
3. Em "depois do pagamento", configura o redirecionamento para:
   `https://SEU-SITE.vercel.app?unlocked=1`
4. Copia o link e cola no `index.html`, na linha:
   ```js
   const STRIPE_PAYMENT_LINK = "COLE_AQUI_SEU_LINK_DO_STRIPE";
   ```
5. `git add . && git commit -m "stripe link" && git push` → o Vercel atualiza sozinho.

## O que o site já faz

- Formulário → gera um documento em tempo real ao lado
- Baixa em PDF (via impressão do navegador)
- Idiomas: PT / EN / ES
- Moedas: R$ / $ / € / £
- Modelos prontos por profissão (dev, designer, fotógrafo, consultor)
- Logo do freelancer (fica salvo no navegador do usuário)
- Numeração sequencial dos orçamentos (salva no navegador)
- Desconto e taxa em %
- Botões de enviar por WhatsApp / e-mail
- Marca d'água removida após pagamento de R$1 (Stripe)

## Ideias para depois

- Domínio próprio (grátis no Vercel, só precisa ter um domínio comprado em algum lugar)
- Página simples de "obrigado" pós-pagamento
- Analytics grátis (Vercel Analytics ou Plausible) para ver quantas pessoas visitam
