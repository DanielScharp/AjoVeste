<div align="center">

# 👕 Ajo.Veste · Loja streetwear com checkout Stripe

**Uma loja virtual completa para uma marca de streetwear cristão: o cliente escolhe a peça, calcula o frete pelo CEP e paga sem sair da página, com o pagamento processado pelo Stripe.**

[![Next.js](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-19-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?style=for-the-badge&logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Stripe](https://img.shields.io/badge/Stripe-Checkout-635BFF?style=for-the-badge&logo=stripe&logoColor=white)](https://stripe.com/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Melhor Envio](https://img.shields.io/badge/Frete-Melhor_Envio-1E3A8A?style=for-the-badge)](https://melhorenvio.com.br/)

</div>

---

## 📌 Sobre o projeto

A **Ajo.Veste** é uma marca de moletons streetwear com mensagens de fé. A coleção atual é inspirada em 2 Timóteo 3:14 e carrega o lema *"Tu, porém, vai até o fim"*.

A marca precisava de mais do que uma vitrine: precisava **vender de verdade**. Muitas lojas pequenas mostram os produtos e mandam o cliente para o WhatsApp, onde o pedido, o frete e o pagamento são combinados à mão. Este projeto resolve isso com um **fluxo de compra de ponta a ponta dentro do próprio site**:

1. o cliente vê a coleção e abre os detalhes de uma peça;
2. escolhe **cor, tamanho e quantidade**;
3. digita o **CEP** e escolhe entre opções reais de frete (PAC, SEDEX e outras);
4. preenche endereço, telefone e dados de pagamento em um **checkout do Stripe embutido na página**;
5. o pagamento é processado e o pedido chega ao painel do Stripe com **todos os detalhes** (peça, cor, tamanho, quantidade e frete escolhido).

O coração do projeto é essa **integração com o Stripe**, que transforma uma página bonita em uma loja capaz de receber pagamentos.

---

## 💳 Destaque: a integração com o Stripe

### O Stripe é a loja inteira, não só o pagamento

O Stripe aqui faz dois papéis:

- **Catálogo de produtos.** Os moletons são cadastrados no painel do Stripe (nome, descrição, fotos e preço). O site busca esses produtos automaticamente, então **cadastrar ou editar uma peça não exige mexer no código**. Cores e tamanhos de cada produto também podem ser definidos no próprio Stripe, nos metadados do produto; se não forem informados, o site usa uma lista padrão.
- **Pagamento.** Quando o cliente clica em "Fazer Pedido", o servidor cria uma **sessão de Checkout** no Stripe e o formulário de pagamento aparece **dentro do próprio modal da loja**, sem redirecionar para outro site.

### Como uma compra acontece por dentro

```text
 Cliente                       Servidor (Next.js)                    Serviços externos
 ───────                       ──────────────────                    ─────────────────
 Abre a loja        ─────────▶ Busca produtos ativos ──────────────▶ Stripe (catálogo)
 Escolhe cor/tamanho
 Digita o CEP       ─────────▶ Calcula o frete ────────────────────▶ Melhor Envio
 Escolhe o frete
 Clica "Fazer Pedido" ───────▶ Cria a sessão de Checkout ──────────▶ Stripe (pagamento)
                    ◀───────── Devolve uma chave temporária
 Checkout embutido aparece
 Paga com segurança ──────────────────────────────────────────────▶ Stripe processa
                                                                     e registra o pedido
```

### O que o código garante

| | Detalhe | Por que importa |
|---|---|---|
| 🔒 | **O preço do produto vem do Stripe, não do navegador** | O site envia apenas o *ID* do produto. O servidor busca o preço oficial no Stripe antes de criar a cobrança, então ninguém consegue alterar o valor pelo navegador. |
| 🗝️ | **Chave secreta só no servidor** | O cliente do Stripe é marcado como `server-only`: se alguém tentar importá-lo em um componente do navegador, o build falha. No navegador fica apenas a chave pública. |
| 🚚 | **Frete entra na mesma cobrança** | A opção escolhida vira um item separado no checkout ("Frete - SEDEX", por exemplo), com transportadora e prazo na descrição. O cliente paga produto e entrega de uma vez. |
| 🧾 | **Pedido completo registrado no Stripe** | Cor, tamanho, quantidade, transportadora, valor e prazo do frete vão nos metadados da sessão e do pagamento. Quem administra a loja vê tudo direto no painel do Stripe. |
| 📦 | **Dados de entrega coletados no checkout** | O Stripe pede o endereço (restrito ao Brasil) e o telefone do cliente, que ficam junto com o pedido. |
| 💬 | **Resumo do pedido no botão de pagar** | Um texto personalizado logo acima do botão de pagamento repete produto, tamanho, cor, quantidade e frete, para o cliente conferir antes de confirmar. |
| ✅ | **Confirmação sem sair da página** | O checkout está configurado para não redirecionar ao final. A confirmação do pagamento é exibida pelo próprio Stripe, dentro do modal. |
| 🔄 | **Checkout sempre atualizado** | Se o cliente volta e muda tamanho, cor, quantidade ou frete, uma nova sessão é criada automaticamente com os dados novos. |

> [!NOTE]
> Os meios de pagamento exibidos (cartão e outros) dependem do que estiver ativado na conta Stripe. O projeto **ainda não usa webhooks**: a confirmação do pagamento fica a cargo do Stripe e o pedido é consultado pelo painel. Automatizar o pós-venda está em [Próximos passos](#️-próximos-passos).

---

## ✨ Funcionalidades

### 🛍️ Vitrine

| | Funcionalidade | O que faz |
|---|---|---|
| 🎬 | **Vídeo controlado pela rolagem** | No computador, o vídeo de abertura avança e volta conforme o visitante rola a página, com movimento suavizado. No celular, ele vira um vídeo em loop, mais leve. |
| 🧥 | **Coleção vinda do Stripe** | A grade de produtos é montada no servidor com os itens ativos do Stripe, já com o preço formatado em reais. |
| 🔍 | **Detalhes com zoom** | Ao abrir uma peça, o visitante navega pelas fotos, vê miniaturas e amplia a imagem em 2,5x, com o zoom seguindo a posição do mouse. |
| 📖 | **Seção sobre a marca** | Conta a história e a proposta da Ajo.Veste, com a referência bíblica que inspira a coleção. |

### 🛒 Compra

| | Funcionalidade | O que faz |
|---|---|---|
| 🎨 | **Escolha de cor e tamanho** | Cores exibidas como amostras e tamanhos de P a XGG. O botão de compra só libera depois das duas escolhas. |
| ➕ | **Quantidade** | De 1 a 10 unidades por pedido. |
| 🚚 | **Cálculo de frete por CEP** | O CEP é formatado enquanto o cliente digita e o site mostra as opções de entrega com transportadora, logotipo, prazo, preço e desconto, quando houver. |
| 💳 | **Checkout embutido** | Resumo do pedido no topo e formulário de pagamento do Stripe logo abaixo, no mesmo modal, com botão para voltar e ajustar a escolha. |

### 📱 Experiência

| | Funcionalidade | O que faz |
|---|---|---|
| 📐 | **Layout responsivo** | O modal de produto muda de duas colunas (computador) para imagem em cima e detalhes embaixo (celular). |
| 🧭 | **Menu fixo com rolagem suave** | Leva às seções da página descontando a altura do menu. |
| ♿ | **Acessibilidade** | Títulos e descrições ocultos para leitores de tela nos modais e rótulos em todos os botões de ícone. |

---

## 🧰 Tecnologias

**Base da aplicação**
- **[Next.js 16](https://nextjs.org/)** com App Router, **[React 19](https://react.dev/)** e **[TypeScript](https://www.typescriptlang.org/)**.
- **Server Components** para buscar os produtos no servidor e **Server Actions** para criar o checkout e calcular o frete, sem precisar escrever rotas de API.

**Pagamentos e frete**
- **[Stripe](https://stripe.com/)**: SDK oficial no servidor (`stripe`) e **Embedded Checkout** no navegador (`@stripe/react-stripe-js` e `@stripe/stripe-js`).
- **[Melhor Envio](https://melhorenvio.com.br/)**: API de cotação de frete com várias transportadoras, com suporte ao ambiente de testes (sandbox).

**Interface**
- **[Tailwind CSS 4](https://tailwindcss.com/)** com paleta própria da marca (azul-marinho e tons de areia).
- **[shadcn/ui](https://ui.shadcn.com/)** sobre **[Radix UI](https://www.radix-ui.com/)** para componentes acessíveis, como o modal de produto.
- **[Lucide](https://lucide.dev/)** para ícones e as fontes **Cormorant Garamond** e **Inter**, via `next/font`.

**Monitoramento**
- **[Vercel Analytics](https://vercel.com/analytics)**, ativado apenas em produção.

---

## 🧠 Decisões e diferenciais

**Stripe como "back-office" da loja.**
Em vez de criar um banco de dados e um painel administrativo, o projeto usa o Stripe como fonte única de produtos, preços e pedidos. Para uma marca pequena, isso significa menos infraestrutura para manter e um painel profissional pronto para acompanhar as vendas.

**Checkout embutido em vez de redirecionamento.**
O cliente nunca sai do site. O formulário do Stripe aparece dentro do modal do produto, mantendo a identidade visual da marca e reduzindo a sensação de "pular" para outro lugar na hora de pagar, um dos momentos em que mais se perdem compras.

**Segurança pensada desde o começo.**
O valor cobrado pelo produto é sempre buscado no Stripe pelo servidor, e a chave secreta fica protegida pelo pacote `server-only`. O navegador só conhece a chave pública e uma chave temporária da sessão de pagamento.

**Frete real, não uma tabela fixa.**
A cotação é feita na hora, na API do Melhor Envio, considerando o CEP de destino, a quantidade de peças (que muda peso e altura do pacote) e o valor declarado para o seguro. O resultado entra na própria cobrança do Stripe.

**Server Actions no lugar de uma API própria.**
Criar o checkout e calcular o frete são funções do servidor chamadas diretamente pelos componentes. O código fica mais curto, tipado de ponta a ponta e sem rotas HTTP para manter.

**Detalhes de interface que passam cuidado.**
A animação do vídeo usa interpolação suave e evita pedir um novo quadro ao navegador enquanto o anterior ainda está carregando, o que deixa a rolagem fluida. No celular, onde esse efeito costuma travar, ele é trocado por um vídeo em loop.

---

## 🗂️ Estrutura do projeto

```text
AjoVeste/
├── app/
│   ├── page.tsx                    # Página única: menu, vídeo, coleção, sobre e contato
│   ├── layout.tsx                  # Fontes, metadados e Vercel Analytics
│   └── actions/
│       ├── stripe.ts               # Server Action que cria a sessão de Checkout
│       └── shipping.ts             # Server Action que calcula o frete
├── lib/
│   ├── stripe.ts                   # Cliente do Stripe (somente servidor)
│   ├── products.ts                 # Busca e formata os produtos cadastrados no Stripe
│   └── melhor-envio.ts             # Integração com a API de frete
├── components/
│   ├── product-grid.tsx            # Grade da coleção (renderizada no servidor)
│   ├── product-modal.tsx           # Fotos com zoom, cor, tamanho, quantidade e frete
│   ├── shipping-calculator.tsx     # Campo de CEP e lista de opções de entrega
│   ├── checkout.tsx                # Resumo do pedido e Checkout embutido do Stripe
│   ├── scroll-video-hero.tsx       # Vídeo de abertura controlado pela rolagem
│   ├── about-section.tsx           # História da marca
│   ├── navigation.tsx / footer.tsx # Menu fixo e rodapé com contatos
│   └── ui/                         # Componentes base do shadcn/ui
└── public/                         # Logotipo, ícones e imagens da marca
```

---

## 🚀 Como rodar localmente

**Pré-requisitos:** [Node.js](https://nodejs.org/) 20 ou superior, uma conta no [Stripe](https://stripe.com/) (o modo de teste é gratuito) e um token da API do [Melhor Envio](https://melhorenvio.com.br/) (há um ambiente sandbox para testes).

```bash
# 1. Clone o repositório
git clone https://github.com/DanielScharp/AjoVeste.git
cd AjoVeste

# 2. Instale as dependências (o projeto usa pnpm, mas npm também funciona)
pnpm install

# 3. Crie o arquivo .env.local com as variáveis abaixo

# 4. Rode em modo de desenvolvimento
pnpm dev
```

A aplicação fica disponível em `http://localhost:3000`.

### Variáveis de ambiente

Crie um arquivo `.env.local` na raiz com as suas próprias chaves:

| Variável | Para quê |
|---|---|
| `STRIPE_SECRET_KEY` | Chave secreta do Stripe, usada só no servidor |
| `NEXT_PUBLIC_STRIPE_PUBLISHABLE_KEY` | Chave pública do Stripe, usada pelo checkout no navegador |
| `MELHOR_ENVIO_TOKEN` | Token de acesso à API do Melhor Envio |
| `MELHOR_ENVIO_SANDBOX` | `true` para usar o ambiente de testes do Melhor Envio |
| `ORIGIN_POSTAL_CODE` | CEP de onde os pedidos saem (opcional, tem um valor padrão) |

### Cadastrando produtos

No painel do Stripe, crie produtos **ativos** com um **preço padrão** e fotos. Para definir cores e tamanhos específicos, adicione nos metadados do produto:

| Chave | Exemplo de valor |
|---|---|
| `colors` | `[{"name":"Preto","hex":"#1A1A1A"}]` |
| `sizes` | `["P","M","G"]` |

Para testar uma compra no modo de teste, use os [cartões de teste do Stripe](https://docs.stripe.com/testing), como `4242 4242 4242 4242`, com qualquer data futura e qualquer CVC.

### Comandos disponíveis

| Comando | Para quê |
|---|---|
| `pnpm dev` | Inicia o servidor de desenvolvimento |
| `pnpm build` | Gera a versão de produção |
| `pnpm start` | Serve a versão de produção |

---

## 🛣️ Próximos passos

**Pós-venda e pagamentos**
- [ ] Webhook do Stripe para confirmar pagamentos no servidor e disparar ações automáticas (e-mail ao cliente, aviso à loja)
- [ ] Página de "pedido confirmado" própria, com número do pedido e resumo da compra
- [ ] Recalcular o frete no servidor antes de criar a cobrança, em vez de confiar no valor enviado pelo navegador
- [ ] Gerar a etiqueta de envio no Melhor Envio a partir do pedido pago

**Loja**
- [ ] Carrinho para comprar peças diferentes no mesmo pedido
- [ ] Controle de estoque por cor e tamanho
- [ ] Guia de tamanhos (o botão já existe na interface)
- [ ] Número de WhatsApp real no rodapé

**Qualidade**
- [ ] Reativar a checagem de tipos no build (hoje ela está desativada em `next.config.mjs`)
- [ ] Testes automatizados para o fluxo de checkout e o cálculo de frete

---

## 📫 Contato

<div align="center">

Gostou do projeto ou quer conversar sobre uma oportunidade? Vou adorar ouvir você.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-daniel--scharp-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/daniel-scharp/)
[![E-mail](https://img.shields.io/badge/E--mail-contato@danielscharp.com.br-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:contato@danielscharp.com.br)
[![GitHub](https://img.shields.io/badge/GitHub-DanielScharp-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/DanielScharp)

Feito com dedicação por **Daniel Scharp**

</div>
