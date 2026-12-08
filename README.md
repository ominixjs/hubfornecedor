# HubFornecedor

Plataforma que conecta fornecedores e marketplaces: catálogo, logística, cursos e integrações com Bling.

Site no ar: https://ominixjs.github.io/hubfornecedor/

## O que faz

- Catálogo de produtos dos fornecedores, com busca, filtros e detalhes
- Fornecedores: lista, perfil, avaliação e desempenho
- Pedidos e logística: fluxo completo, rastreio, devolução e troca
- Painel de estatísticas: vendas, GMV, ticket médio, gráficos por dia e por marketplace
- Financeiro: comissões, repasses, extrato e exportação CSV
- Meus Anúncios: produtos anunciados, adicionar anúncio e gerenciar (editar preço/estoque, pausar/ativar, duplicar, excluir) direto no site
- Academia (Cursos): Como vender no marketplace, Precificação e margem, Logística e envios, Fotos e anúncios que vendem — só para clientes cadastrados
- Precificador: simulador de preço com taxas, frete e parcelas
- Integrações: Mercado Livre, Shopee, Amazon, Magalu, loja própria (Shopify, Nuvemshop, WooCommerce) e Bling ERP — só para clientes cadastrados
- Tutoriais: passo a passo para cadastrar produto, criar anúncio, conectar loja, calcular preço e frete e gerenciar pedidos
- Central de Ajuda: FAQ pesquisável e formulário de contato
- Comunidade no WhatsApp: botão "Entrar na comunidade no WhatsApp" (link a configurar)
- Controle de versões: só aqui no README, no GitHub (sem página de versões no site)
- Endereço de CTE da empresa: só copiar — use este endereço para cálculo de frete e devolução
- Planos: Básico R$ 49/mês, Profissional R$ 99/mês, Empresarial R$ 199/mês (anual com 20% OFF)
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
