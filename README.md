# HubFornecedor


Plataforma que conecta fornecedores e marketplaces: catálogo, logística, cursos e integrações com Bling.


Site no ar: https://ominixjs.github.io/hubfornecedor/


## O que faz


- Catálogo de produtos dos fornecedores, com busca, filtros e detalhes — botão Anunciar em cada produto, com cálculo de margem e taxas

- Fornecedores: lista, perfil, avaliação e desempenho

- Pedidos e logística: fluxo completo, rastreio, devolução e troca

- Painel de estatísticas: vendas, GMV, ticket médio, gráficos por dia e por marketplace

- Dashboards do cliente e do fornecedor: vendas do dia, comparativo (hoje/ontem/7/30 dias), ticket médio, taxas e lucro final

- Financeiro: comissões, repasses, extrato e exportação CSV — saldo do fornecedor (disponível, a receber, total) com Processar compra ao receber o pedido

- Histórico de pedidos no painel do fornecedor e do cliente: data, número, produto, marketplace, valor, status (incluindo Cancelado), detalhe, busca e filtros

- Meus Anúncios: produtos anunciados, adicionar anúncio e gerenciar (editar preço/estoque, pausar/ativar, duplicar, excluir) direto no site

- Academia (Cursos): Como vender no marketplace, Precificação e margem, Logística e envios, Fotos e anúncios que vendem — só para clientes cadastrados

- Precificador: simulador de preço com taxas, frete e parcelas

- Integrações: Mercado Livre, Shopee, Amazon, Magalu, loja própria (Shopify, Nuvemshop, WooCommerce) e Bling ERP — só para clientes cadastrados

- Tutoriais: passo a passo para cadastrar produto, criar anúncio, conectar loja, calcular preço e frete e gerenciar pedidos

- Central de Ajuda: FAQ pesquisável e formulário de contato

- Comunidade no WhatsApp: botão "Entrar na comunidade no WhatsApp" (link a configurar)

- Controle de versões: só aqui no README, no GitHub (sem página de versões no site)

- Endereço de CTE da empresa: só copiar — use este endereço para cálculo de frete e devolução

- Planos para lojistas: Básico R$ 49/mês, Profissional R$ 99/mês, Empresarial R$ 199/mês (anual com 20% OFF) — fornecedor não tem plano: cadastra-se grátis e anuncia

- Login por perfil: Fornecedor, Cliente e Admin (acessos de demonstração preenchidos)


## Como rodar


Site estático, sem backend. Basta abrir o `index.html` gerado (arquivo único) ou servir a pasta:

```bash
npm install
npm run build
```

O build gera um único `index.html` pronto para o GitHub Pages.


## Publicação


GitHub Pages — Deploy from a branch, branch `main`, pasta `/ (raiz)`, HTTPS.


## Versões


- **v1.0** — Primeira publicação: catálogo, fornecedores, pedidos, logística, financeiro e configurações

- **v2.0** — Visual Modelo A (verde/creme) e login por perfil (Fornecedor, Cliente, Admin)

- **v3.0** — Cursos, Precificador, endereço de CTE e integrações com Bling

- **v4.0** — Anúncios e gerenciamento (adicionar, editar, pausar, duplicar, excluir) e controle de versões

- **v4.1** — Sem endereço de repasses; tutorial com fluxo do fornecedor (etiqueta até envio ao marketplace); seção de fornecedores virou catálogo de produtos; versões só no GitHub; avaliações só para o cliente

- **v4.2** — Correção de layout no celular: cabeçalho da home com ícones agrupados à direita, sem vão; tabelas rolam dentro do cartão, sem estourar a largura da página nem faixa em branco na borda direita

- **v4.3** — Contato com o suporte HubFornecedor; área só do fornecedor (receber pedido, imprimir etiqueta, vendas, estoque); cliente sem endereços e sem avaliações; CTE para envio/recebimento conforme o status; telas CRUD com confirmação antes de excluir e tela de edição; pedido não é excluído — vira cancelamento com confirmação e fica registrado como cancelado; hambúrguer entre 768 e 1023px

- **v4.4** — Histórico de pedidos no painel do fornecedor e do cliente (data, número, produto, marketplace, valor, status incluindo Cancelado, detalhe, busca e filtros por status/data/marketplace); correção do botão de tema duplicado entre 768 e 1023px

- **v4.5** — Catálogo por perfil (HubFornecedor disponibiliza o catálogo, fornecedores cadastrados adicionam produtos; cliente só visualiza e anuncia; admin só visualiza); cancelamento só no status Recebido; Saldo do fornecedor (disponível, a receber, total) com "Processar compra" ao receber o pedido

- **v4.6** — Dashboards do cliente e do fornecedor (vendas do dia, comparativo hoje/ontem/7/30 dias, ticket médio, taxas, lucro final); botão Anunciar em cada produto do catálogo, com detalhes do produto e cálculo de margem e taxas (CPF/CNPJ, por canal); catálogo com melhores produtos do dia e estoque por fornecedor; só a HubFornecedor muda o status do pedido após o envio; menu em grupos (Operação, Controle, Crescimento, Rede e conta); atalhos por seção; Configurações com taxas extras (ex.: MEI); fornecedor sem plano — só se cadastra e anuncia (planos são para lojistas)

- **v4.6 — ajustes (10/12/2026)** — Calculadora de preço precisa em Criar anúncio e no Precificador (taxas por canal com fontes: ML Clássico 12%, ML Premium 17%, Shopee por faixa, Amazon 15% + mín. R$ 1, Magalu 18% + R$ 5 só CNPJ, loja própria 4% estimativa; lucro como markup sobre o custo do fornecedor; Estratégico 15%/25%/40% e Manual; seletor de loja só com o nome e tarifas exibidas ao selecionar; CPF/CNPJ exclusivo, sem seletor no anúncio); fornecedor sem Estoque e catálogo só com os próprios produtos (Editar/Remover/Pausar, sem Anunciar); menu de 3 pontos nas áreas de pouco espaço; financeiro do admin só com clientes que assinaram um plano; Ranking de vendas do cliente; Desempenho dos clientes no admin; admin enxuto (sem Planos, Cursos, Integrações e Tutoriais — só acompanha o sistema, cadastros e dados); perfil mostra se a conta é CPF ou CNPJ; detalhe do pedido em Meus pedidos com "Ver no catálogo"; fotos do produto no topo do Criar anúncio
