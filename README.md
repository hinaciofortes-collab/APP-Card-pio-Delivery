# APP-Card-pio-Delivery
Aplicação SaaS de Cardápio Digital para Delivery do hinacio com vibe coding
PRD Refinado no Copilot Web:

****Markdown
PROMPT 1 (VERSÃO REFINADA - ARQUITETURA + SUPABASE + SQL + RLS)
Plain Text

Crie a estrutura base completa de uma aplicação SaaS de Cardápio Digital para Delivery utilizando:

- React
- TypeScript
- Vite
- TailwindCSS
- Supabase
- React Router
- React Hook Form
- Zod

IMPORTANTE:

Este prompt deve focar exclusivamente em:

- Arquitetura da aplicação
- Banco de dados Supabase
- Autenticação
- Autorização
- RLS
- Storage
- Models
- Tipagens
- Rotas protegidas

Não construir telas completas ainda.

==================================================
REGRAS DE NEGÓCIO
==================================================

Existem apenas dois perfis:

ADMIN
CLIENTE

ADMIN:
- Pode gerenciar produtos
- Pode gerenciar pedidos
- Pode configurar delivery
- Pode visualizar relatórios

CLIENTE:
- Pode visualizar cardápio
- Pode realizar pedidos
- Pode consultar status dos próprios pedidos

==================================================
AUTENTICAÇÃO
==================================================

Utilizar Supabase Auth.

Criar tabela profiles vinculada ao auth.users.

Campos:

id UUID PK
email TEXT
full_name TEXT
phone TEXT
role TEXT
created_at TIMESTAMP

Role permitidas:

ADMIN
CLIENTE

Sempre criar profile automaticamente após cadastro.

Criar trigger para inserção automática.

==================================================
VALIDAÇÕES CLIENTE
==================================================

Nome Completo

- Obrigatório
- Apenas letras
- Aceitar espaços
- Não aceitar números
- Não aceitar caracteres especiais
- mínimo 5 caracteres

Email

- Obrigatório
- Validar formato

Telefone

- Obrigatório
- Aceitar apenas números
- Exatamente 11 dígitos

Exemplo válido:
11999998888

CEP

- Obrigatório
- Aceitar apenas números
- Exatamente 8 dígitos

==================================================
ESTRUTURA DO BANCO
==================================================

Criar SQL migration completa.

Criar seguintes enums:

order_status

NOVO
APROVADO
EM_PREPARO
SAIU_PARA_ENTREGA
ENTREGUE
CANCELADO

payment_method

PIX
CREDITO
DEBITO

==================================================
TABELA PROFILES
==================================================

id UUID PK
email TEXT NOT NULL
full_name TEXT NOT NULL
phone VARCHAR(11)
role TEXT NOT NULL DEFAULT 'CLIENTE'
created_at TIMESTAMP DEFAULT NOW()

==================================================
TABELA PRODUCTS
==================================================

id UUID PK
name TEXT NOT NULL
description TEXT
price NUMERIC(10,2) NOT NULL

image_url TEXT

active BOOLEAN DEFAULT TRUE

created_at TIMESTAMP

Adicionar índices necessários.

==================================================
TABELA EXTRAS
==================================================

id UUID PK
name TEXT NOT NULL
price NUMERIC(10,2)

active BOOLEAN DEFAULT TRUE

created_at TIMESTAMP

==================================================
TABELA PRODUCT_EXTRAS
==================================================

id UUID PK

product_id UUID
extra_id UUID

FK para products
FK para extras

==================================================
TABELA ORDERS
==================================================

id UUID PK

order_number BIGINT UNIQUE

client_id UUID

customer_name TEXT

customer_email TEXT

customer_phone VARCHAR(11)

customer_cep VARCHAR(8)

subtotal NUMERIC(10,2)

delivery_fee NUMERIC(10,2)

total NUMERIC(10,2)

payment_method payment_method

status order_status

notes TEXT

created_at TIMESTAMP

updated_at TIMESTAMP

==================================================
NUMERAÇÃO DOS PEDIDOS
==================================================

Implementar sequência automática:

1001
1002
1003
1004

Sem UUID visível para usuário.

==================================================
TABELA ORDER_ITEMS
==================================================

id UUID PK

order_id UUID

product_id UUID

quantity INTEGER

unit_price NUMERIC(10,2)

total_price NUMERIC(10,2)

==================================================
TABELA ORDER_ITEM_EXTRAS
==================================================

id UUID PK

order_item_id UUID

extra_id UUID

extra_price NUMERIC(10,2)

==================================================
TABELA DELIVERY_SETTINGS
==================================================

Apenas um registro ativo.

Campos:

id UUID

store_cep VARCHAR(8)

delivery_zip_start VARCHAR(8)

delivery_zip_end VARCHAR(8)

delivery_fee NUMERIC(10,2)

free_delivery BOOLEAN

updated_at TIMESTAMP

==================================================
TABELA WHATSAPP_LOGS
==================================================

id UUID

order_id UUID

phone VARCHAR(11)

message_type TEXT

status TEXT

created_at TIMESTAMP

==================================================
SUPABASE STORAGE
==================================================

Criar bucket:

products

Configurar para armazenar imagens dos produtos.

Permitir upload apenas para ADMIN.

Permitir leitura pública das imagens.

==================================================
ROW LEVEL SECURITY
==================================================

Habilitar RLS em todas as tabelas.

PROFILES

ADMIN:
- acesso total

CLIENTE:
- visualizar e editar apenas seu próprio perfil

==================================================
PRODUCTS
==================================================

CLIENTE:
- apenas leitura

ADMIN:
- CRUD completo

==================================================
EXTRAS
==================================================

CLIENTE:
- leitura

ADMIN:
- CRUD completo

==================================================
ORDERS
==================================================

CLIENTE:
- criar pedidos
- visualizar apenas próprios pedidos

ADMIN:
- acesso total

==================================================
ORDER_ITEMS
==================================================

CLIENTE:
- acesso apenas aos itens ligados aos próprios pedidos

ADMIN:
- acesso total

==================================================
DELIVERY_SETTINGS
==================================================

CLIENTE:
- apenas leitura

ADMIN:
- CRUD completo

==================================================
WHATSAPP_LOGS
==================================================

somente ADMIN

==================================================
TRIGGERS
==================================================

Criar trigger para:

1) Criar profile automaticamente após cadastro.

2) Atualizar campo updated_at dos pedidos.

3) Gerar order_number automaticamente.

==================================================
TIPAGENS TYPESCRIPT
==================================================

Gerar tipos TypeScript baseados nas tabelas.

Não utilizar any.

==================================================
ROTAS
==================================================

Criar somente estrutura de rotas.

Públicas:

/
/menu
/checkout
/order/:id

Administrativas:

/admin/login
/admin/dashboard
/admin/products
/admin/orders
/admin/settings
/admin/reports

==================================================
PROTEÇÃO DE ROTAS
==================================================

Implementar:

AdminRoute
ProtectedRoute

ADMIN acessa somente rotas administrativas.

CLIENTE acessa somente área pública.

==================================================
PREPARAÇÃO PARA WEBHOOKS
==================================================

Preparar arquitetura para futuras Edge Functions do Supabase.

Criar estrutura inicial para:

Pedido aprovado
Pedido saiu para entrega

Esses eventos serão usados futuramente para integração WhatsApp.

==================================================
OBJETIVO FINAL
==================================================

Entregar:

- SQL migration completa
- Policies RLS completas
- Triggers
- Enums
- Storage
- Estrutura de Auth
- Estrutura TypeScript
- Estrutura de rotas
- Estrutura de pastas do projeto

Sem criar telas complexas ainda.


Adicionar histórico de status e auditoria:

1. Histórico de Status dos Pedidos

Adicione após a tabela ORDERS:

==================================================
TABELA ORDER_STATUS_HISTORY
==================================================

Objetivo:

Registrar todo histórico de movimentação dos pedidos.

Campos:

id UUID PK

order_id UUID NOT NULL

previous_status order_status

new_status order_status NOT NULL

changed_by UUID

notes TEXT

created_at TIMESTAMP DEFAULT NOW()

FK:
- order_id -> orders(id)
- changed_by -> profiles(id)

Regras:

Sempre que o status do pedido for alterado:

NOVO → APROVADO
APROVADO → EM_PREPARO
EM_PREPARO → SAIU_PARA_ENTREGA
SAIU_PARA_ENTREGA → ENTREGUE

Registrar automaticamente o evento nesta tabela.

Nenhuma alteração de status pode ocorrer sem gerar histórico.

O histórico deve permanecer imutável.

Não permitir UPDATE ou DELETE.
Somente INSERT automático.

2. Auditoria Completa

Adicionar nova tabela:

==================================================
TABELA AUDIT_LOGS
==================================================

Objetivo:

Registrar ações administrativas realizadas no sistema.

Campos:

id UUID PK

user_id UUID

entity_type TEXT

entity_id UUID

action TEXT

old_data JSONB

new_data JSONB

ip_address TEXT

created_at TIMESTAMP DEFAULT NOW()

FK:

user_id -> profiles(id)


3. Eventos Auditáveis

Especificar para o Lovable:

Registrar auditoria automática para:

PRODUTOS

- criação
- atualização
- exclusão lógica
- ativação
- desativação

PEDIDOS

- aprovação
- alteração de status
- cancelamento

CONFIGURAÇÕES

- alteração de frete
- alteração de CEP da loja
- ativação de frete grátis

USUÁRIOS ADMIN

- login bem sucedido
- criação
- alteração de perfil
  

4. Soft Delete (muito importante)

Você ainda não tinha isso.
Substituir exclusão física por:

Adicionar às tabelas:

products
extras

Campo:

deleted_at TIMESTAMP NULL

Regras:

Não realizar DELETE físico.

Ao excluir:

preencher deleted_at

Itens com deleted_at preenchido:

- não aparecem para clientes
- permanecem disponíveis em relatórios históricos

Implementar views para consulta apenas de registros ativos.


5. Trigger Automática para Histórico

Adicionar explicitamente:

==================================================
TRIGGER STATUS HISTORY
==================================================

Criar trigger PostgreSQL.

Quando orders.status for alterado:

Inserir registro em:

order_status_history

com:

order_id
previous_status
new_status
changed_by
created_at

Registrar automaticamente.

Não depender do frontend.


6. Trigger Automática para Auditoria
   
 ==================================================
TRIGGER AUDIT LOGS
==================================================

Criar trigger PostgreSQL para auditoria.

Monitorar:

products
extras
orders
delivery_settings

Capturar:

INSERT
UPDATE
SOFT DELETE

Salvar:

old_data
new_data

em formato JSONB.

A auditoria deve ocorrer no banco de dados e não apenas na aplicação.


7. RLS da Auditoria

Adicionar:

==================================================
RLS - AUDIT_LOGS
==================================================

ADMIN

- leitura total

CLIENTE

- sem acesso

Nenhum usuário pode editar ou excluir registros de auditoria.


8. Relatórios Futuros

Já preparar a modelagem:

==================================================
MÉTRICAS FUTURAS
==================================================

A modelagem deve permitir cálculo de:

- pedidos por dia
- pedidos por período
- ticket médio
- pedidos entregues
- pedidos cancelados
- tempo médio de entrega
- tempo médio em cada etapa do kanban

Utilizar dados de orders e order_status_history.


PROMPT 2 (CARDÁPIO DIGITAL + CHECKOUT + EXPERIÊNCIA DO CLIENTE)
Utilize toda a estrutura de banco de dados, autenticação, RLS e rotas criada anteriormente.

O objetivo deste prompt é construir toda a experiência do cliente desde a navegação no cardápio até a finalização do pedido.

Não criar dashboard administrativo neste momento.

==================================================
OBJETIVO
==================================================

Criar:

- Página pública do cardápio
- Página de detalhes do produto
- Carrinho
- Checkout
- Cadastro obrigatório do cliente
- Resumo do pedido
- Validação de entrega por CEP
- Tela de acompanhamento do pedido

Experiência totalmente responsiva com foco mobile-first.

==================================================
PÁGINA DO CARDÁPIO
==================================================

Rota:

/menu

Exibir produtos ativos cadastrados.

Cada card deve apresentar:

- foto do produto
- nome
- descrição resumida
- preço
- botão adicionar

Ordenar produtos por nome.

Exibir estado de loading.

Exibir estado vazio caso não existam produtos cadastrados.

Implementar busca em tempo real por:

- nome
- ingrediente
- descrição

Implementar paginação ou infinite scroll.

==================================================
DETALHE DO PRODUTO
==================================================

Ao clicar no produto abrir modal ou página dedicada.

Exibir:

- foto em tamanho maior
- nome
- descrição completa
- preço base

==================================================
SELEÇÃO DE ADICIONAIS
==================================================

Listar adicionais vinculados ao produto.

Para cada adicional:

- nome
- preço

Permitir:

- selecionar múltiplos adicionais
- aumentar quantidade se necessário

Atualizar subtotal dinamicamente.

==================================================
CONTROLE DE QUANTIDADE
==================================================

Permitir:

- aumentar quantidade
- diminuir quantidade

Mínimo:

1 unidade

Atualizar valor em tempo real.

==================================================
CARRINHO
==================================================

Carrinho persistente utilizando:

localStorage

Exibir:

- produtos
- adicionais
- quantidade
- subtotal

Permitir:

- remover item
- editar quantidade
- limpar carrinho

Mostrar total atualizado em tempo real.

==================================================
CHECKOUT
==================================================

Rota:

/checkout

Antes de finalizar pedido verificar:

Usuário autenticado.

Caso não esteja:

solicitar login/cadastro.

==================================================
CADASTRO DE CLIENTE
==================================================

Campos obrigatórios:

Nome Completo

Regras:

- obrigatório
- somente letras
- aceitar acentos
- aceitar espaços
- impedir números
- impedir caracteres especiais
- mínimo 5 caracteres

Email

- obrigatório
- formato válido

Telefone

- obrigatório
- somente números
- exatamente 11 dígitos

Exemplo:

11999998888

CEP

- obrigatório
- exatamente 8 dígitos
- apenas números

Exibir máscaras visuais sem alterar dados salvos.

==================================================
VALIDAÇÃO DE ENTREGA
==================================================

Utilizar delivery_settings.

Validar:

CEP Cliente >= delivery_zip_start

e

CEP Cliente <= delivery_zip_end

Se estiver fora:

bloquear finalização da compra.

Exibir mensagem amigável informando que a região ainda não é atendida.

==================================================
CÁLCULO DE FRETE
==================================================

Consultar delivery_settings.

Se free_delivery = true

frete = R$ 0,00

Caso contrário:

usar delivery_fee.

Exibir:

Subtotal

Frete

Total Geral

Atualizar em tempo real.

==================================================
FORMA DE PAGAMENTO
==================================================

Opções:

PIX

CRÉDITO

DÉBITO

Pagamento realizado presencialmente na retirada ou entrega.

Não integrar gateway de pagamento neste momento.

Apenas registrar escolha.

==================================================
OBSERVAÇÕES DO PEDIDO
==================================================

Campo opcional:

Observações para cozinha.

Exemplos:

- sem cebola
- borda mais assada
- cortar em 8 fatias

Limite:

500 caracteres

==================================================
RESUMO FINAL
==================================================

Exibir:

Dados do cliente

Itens

Adicionais

Subtotal

Frete

Forma de pagamento

Total final

==================================================
CONFIRMAÇÃO DO PEDIDO
==================================================

Ao finalizar:

Criar pedido em:

orders

Criar itens em:

order_items

Criar adicionais em:

order_item_extras

Status inicial:

NOVO

Gerar número automático do pedido.

Não permitir duplicidade caso usuário clique várias vezes.

Implementar proteção contra múltiplos envios.

==================================================
TELA DE SUCESSO
==================================================

Após pedido criado:

Redirecionar para:

/order/:id

Exibir:

Pedido recebido com sucesso.

Número do pedido.

Status atual.

Data e hora.

Valor total.

==================================================
ACOMPANHAMENTO DO PEDIDO
==================================================

Rota:

/order/:id

Cliente pode visualizar somente pedidos próprios.

Exibir:

Número do pedido

Status

Data criação

Itens

Adicionais

Forma de pagamento

Valor total

==================================================
TIMELINE DE STATUS
==================================================

Utilizar order_status_history.

Exibir timeline visual:

Pedido Recebido

Pedido Aprovado

Em Preparo

Saiu para Entrega

Entregue

Exibir horário real de cada transição.

==================================================
STATUS VISUAL
==================================================

NOVO

Cor:
azul

APROVADO

Cor:
verde

EM_PREPARO

Cor:
laranja

SAIU_PARA_ENTREGA

Cor:
roxo

ENTREGUE

Cor:
verde escuro

CANCELADO

Cor:
vermelho

==================================================
PERFORMANCE
==================================================

Utilizar:

React Query

Cache inteligente.

Loading states.

Error states.

Skeleton loaders.

==================================================
RESPONSIVIDADE
==================================================

Mobile-first.

Funcionar perfeitamente em:

320px
375px
390px
414px
768px
1024px

==================================================
ACESSIBILIDADE
==================================================

Labels em formulários.

Mensagens de erro claras.

Navegação por teclado.

Contraste adequado.

==================================================
ENTREGAR
==================================================

- Componentes React completos
- Formulários com React Hook Form
- Validação com Zod
- Integração Supabase
- Queries otimizadas
- Carrinho persistente
- Checkout funcional
- Timeline de status
- Experiência pronta para produção


Minha crítica final ao Prompt 2

Eu faria apenas uma melhoria adicional de nível SaaS:

==================================================
TABELA ORDER_SNAPSHOTS
==================================================

Ao criar pedido, armazenar snapshot completo do produto.

Salvar:

nome_produto
descricao_produto
preco_produto

em JSON.

Motivo:

Se o administrador alterar um produto futuramente,
o pedido histórico deve continuar mostrando exatamente
o produto comprado no momento da venda.


PROMPT 3 (PAINEL ADMINISTRATIVO OPERACIONAL)

Utilize toda a arquitetura, banco de dados, autenticação, RLS, auditoria e histórico de status já criados anteriormente.

O objetivo deste prompt é construir toda a área administrativa operacional da aplicação.

Não implementar ainda:

- Relatórios avançados
- Exportação Excel
- Kanban Drag & Drop
- Integrações WhatsApp

Esses itens serão implementados posteriormente.

==================================================
CONTROLE DE ACESSO
==================================================

Todas as rotas administrativas devem estar protegidas.

Somente usuários com role ADMIN podem acessar.

Clientes autenticados devem ser redirecionados para o cardápio.

Implementar verificação de role tanto no frontend quanto através das policies já existentes no Supabase.

==================================================
LAYOUT ADMINISTRATIVO
==================================================

Criar layout administrativo responsivo.

Estrutura:

Sidebar esquerda fixa

Menu:

Dashboard
Produtos
Adicionais
Pedidos
Clientes
Configurações Delivery

Topo:

Nome do usuário logado

Email

Botão logout

==================================================
DASHBOARD ADMINISTRATIVO
==================================================

Rota:

/admin/dashboard

Apresentar indicadores rápidos:

Pedidos Hoje

Pedidos Pendentes

Pedidos Em Preparo

Pedidos Entregues

Pedidos Cancelados

Faturamento Hoje

Ticket Médio Hoje

Últimos Pedidos

==================================================
ATUALIZAÇÃO EM TEMPO REAL
==================================================

Utilizar Supabase Realtime.

Atualizar automaticamente:

- novos pedidos
- mudança de status
- indicadores

Sem necessidade de recarregar página.

==================================================
GESTÃO DE PRODUTOS
==================================================

Rota:

/admin/products

Listar produtos.

Filtros:

Nome

Ativo

Inativo

Ordenação:

Nome

Data de criação

Preço

==================================================
CADASTRO DE PRODUTO
==================================================

Campos:

Nome

Descrição

Preço

Imagem

Status ativo

Validações:

Nome obrigatório

Preço obrigatório

Preço maior que zero

Descrição opcional

Imagem obrigatória

==================================================
UPLOAD DE IMAGEM
==================================================

Utilizar bucket products.

Permitir:

JPG
JPEG
PNG
WEBP

Limite:

5MB

Renomear arquivos utilizando UUID.

Exibir preview antes do upload.

==================================================
EDIÇÃO DE PRODUTO
==================================================

Permitir:

Alterar nome

Alterar descrição

Alterar preço

Trocar imagem

Ativar

Desativar

Registrar auditoria.

==================================================
EXCLUSÃO DE PRODUTO
==================================================

Não realizar DELETE físico.

Executar Soft Delete.

Atualizar campo:

deleted_at

Registrar auditoria.

==================================================
GESTÃO DE ADICIONAIS
==================================================

Rota:

/admin/extras

Cadastrar adicionais.

Exemplos:

Borda Recheada

Catupiry

Cheddar

Queijo Extra

Bacon

==================================================
CADASTRO DE ADICIONAIS
==================================================

Campos:

Nome

Preço

Status ativo

Validações:

Preço maior que zero

Nome obrigatório

==================================================
VINCULAÇÃO PRODUTO x ADICIONAL
==================================================

Ao editar um produto:

Permitir vincular adicionais.

Interface:

Checkbox ou seleção múltipla.

Exibir valor individual do adicional.

==================================================
GESTÃO DE PEDIDOS
==================================================

Rota:

/admin/orders

Listar todos os pedidos.

Filtros:

Número Pedido

Cliente

Telefone

Status

Data

Forma Pagamento

==================================================
LISTA DE PEDIDOS
==================================================

Exibir:

Número Pedido

Cliente

Telefone

Data

Status

Forma Pagamento

Valor Total

==================================================
DETALHE DO PEDIDO
==================================================

Ao abrir pedido exibir:

Dados Cliente

CEP

Telefone

E-mail

==================================================
ITENS DO PEDIDO
==================================================

Para cada item:

Produto

Quantidade

Preço Unitário

Subtotal

Adicionais

==================================================
RESUMO FINANCEIRO
==================================================

Subtotal

Frete

Total

==================================================
ALTERAÇÃO DE STATUS
==================================================

Botões rápidos:

Aprovar Pedido

Cancelar Pedido

Enviar para Preparo

Marcar Entregue

Ao alterar status:

Atualizar tabela orders

Registrar em order_status_history

Registrar em audit_logs

==================================================
BLOQUEIOS DE FLUXO
==================================================

Não permitir regressão de status.

Fluxo permitido:

NOVO

↓

APROVADO

↓

EM_PREPARO

↓

SAIU_PARA_ENTREGA

↓

ENTREGUE

Permitir CANCELADO somente antes de ENTREGUE.

==================================================
HISTÓRICO COMPLETO
==================================================

Mostrar timeline baseada em:

order_status_history

Exibir:

Status anterior

Novo status

Horário

Usuário administrador responsável

==================================================
GESTÃO DE CLIENTES
==================================================

Rota:

/admin/customers

Listar clientes cadastrados.

Campos:

Nome

Email

Telefone

Data Cadastro

Total Pedidos

Valor Total Comprado

Último Pedido

==================================================
VISUALIZAÇÃO DO CLIENTE
==================================================

Ao abrir cliente:

Dados cadastrais

Pedidos realizados

Total gasto

Pedidos cancelados

Ticket médio

==================================================
CONFIGURAÇÕES DE DELIVERY
==================================================

Rota:

/admin/settings

Permitir editar:

CEP Loja

CEP Inicial atendimento

CEP Final atendimento

Valor Frete

Frete grátis

==================================================
VALIDAÇÕES DELIVERY
==================================================

CEP:

8 dígitos

Somente números

Valor frete:

Maior ou igual a zero

==================================================
ALTERAÇÃO CONFIGURAÇÕES
==================================================

Toda alteração deve:

Registrar audit_logs

Registrar usuário responsável

Registrar data atualização

==================================================
LOGS DE AUDITORIA
==================================================

Criar página:

/admin/audit

Listar:

Data

Usuário

Ação

Entidade

ID Registro

==================================================
FILTROS LOGS
==================================================

Por:

Usuário

Data

Tipo ação

Tabela afetada

==================================================
PERMISSÕES
==================================================

Somente ADMIN pode:

Criar produtos

Editar produtos

Alterar status

Editar delivery

Visualizar auditoria

==================================================
QUALIDADE UI
==================================================

Utilizar:

Tailwind

shadcn/ui

TanStack Table

React Query

==================================================
ESTADOS DA INTERFACE
==================================================

Implementar:

Loading

Skeleton

Error State

Empty State

Success State

==================================================
OBJETIVO FINAL
==================================================

Entregar:

- Dashboard operacional
- CRUD completo de produtos
- CRUD completo de adicionais
- Associação produtos e adicionais
- Gestão completa dos pedidos
- Gestão de clientes
- Configurações delivery
- Auditoria administrativa
- Atualizações em tempo real via Supabase Realtime

Sem implementar ainda:

- drag and drop do Kanban
- exportação Excel
- WhatsApp
- métricas avançadas

PROMPT 4 (KANBAN OPERACIONAL + RELATÓRIOS + ANALYTICS)

Utilize toda a arquitetura, banco de dados, auditoria, histórico de status, realtime e permissões criadas anteriormente.

O objetivo deste prompt é construir o centro operacional da pizzaria através de um Kanban em tempo real e relatórios gerenciais.

Não implementar integração WhatsApp ainda.

==================================================
OBJETIVO
==================================================

Criar:

- Kanban operacional
- Drag and Drop
- Métricas em tempo real
- Dashboard gerencial
- Relatórios
- Exportação Excel
- Indicadores de produtividade
- Indicadores financeiros

==================================================
ROTA PRINCIPAL
==================================================

Criar:

/admin/operations

Esta deve ser a tela principal da operação.

Ao acessar o sistema administrativo o usuário deve ser direcionado para esta tela.

==================================================
KANBAN OPERACIONAL
==================================================

Criar painel estilo Trello.

Utilizar:

@dnd-kit

ou alternativa moderna compatível.

Permitir arrastar pedidos entre colunas.

==================================================
COLUNAS DO KANBAN
==================================================

NOVO

APROVADO

EM_PREPARO

SAIU_PARA_ENTREGA

ENTREGUE

CANCELADO

==================================================
ATUALIZAÇÃO AUTOMÁTICA
==================================================

Utilizar Supabase Realtime.

Quando:

- novo pedido chegar
- pedido mudar de status
- pedido for cancelado

Atualizar automaticamente.

Sem refresh.

==================================================
CARD DO PEDIDO
==================================================

Cada card deve exibir:

Número Pedido

Nome Cliente

Telefone

Hora do Pedido

Forma de Pagamento

Valor Total

Quantidade de Itens

==================================================
CORES DOS STATUS
==================================================

NOVO

Azul

APROVADO

Verde

EM_PREPARO

Laranja

SAIU_PARA_ENTREGA

Roxo

ENTREGUE

Verde Escuro

CANCELADO

Vermelho

==================================================
AÇÃO DRAG AND DROP
==================================================

Ao mover um pedido:

Atualizar status

Salvar em orders

Criar histórico em order_status_history

Gerar auditoria em audit_logs

Atualizar métricas automaticamente

==================================================
VALIDAÇÃO DE FLUXO
==================================================

Permitir somente:

NOVO → APROVADO

APROVADO → EM_PREPARO

EM_PREPARO → SAIU_PARA_ENTREGA

SAIU_PARA_ENTREGA → ENTREGUE

==================================================
REGRAS DE NEGÓCIO
==================================================

Não permitir:

ENTREGUE → qualquer outro status

CANCELADO → retorno ao fluxo

Retrocesso de etapas

==================================================
VISUALIZAÇÃO RÁPIDA
==================================================

Ao clicar no card abrir modal com:

Dados do cliente

Telefone

E-mail

CEP

Itens

Adicionais

Observações

Histórico completo

==================================================
CONTADORES DO KANBAN
==================================================

Exibir no topo de cada coluna:

Quantidade de pedidos

Valor financeiro total daquela etapa

Atualização em tempo real

==================================================
TEMPO EM ETAPA
==================================================

Utilizar order_status_history.

Exibir no card:

Tempo atual no estágio.

Exemplo:

35 minutos em preparo

12 minutos aguardando aprovação

==================================================
ALERTA DE SLA
==================================================

Criar indicadores visuais.

Pedido NOVO:

Mais de 10 minutos

Amarelo

Mais de 20 minutos

Vermelho

==================================================
EM PREPARO
==================================================

Mais de 30 minutos

Amarelo

Mais de 45 minutos

Vermelho

==================================================
ENTREGA
==================================================

Mais de 60 minutos desde criação

Vermelho

==================================================
DASHBOARD GERENCIAL
==================================================

Criar página:

/admin/reports

==================================================
PERÍODOS
==================================================

Hoje

Ontem

Últimos 7 dias

Últimos 30 dias

Personalizado

==================================================
INDICADORES PRINCIPAIS
==================================================

Pedidos Totais

Pedidos Entregues

Pedidos Cancelados

Taxa de Cancelamento

Faturamento Bruto

Frete Arrecadado

Ticket Médio

Clientes Únicos

==================================================
MÉTRICAS OPERACIONAIS
==================================================

Tempo Médio Aprovação

Tempo Médio Preparo

Tempo Médio Entrega

Tempo Médio Total Pedido

==================================================
UTILIZAR
==================================================

order_status_history

para todos os cálculos.

==================================================
GRÁFICOS
==================================================

Utilizar Recharts.

==================================================
GRÁFICO 1
==================================================

Pedidos por Dia

Linha temporal.

==================================================
GRÁFICO 2
==================================================

Faturamento por Dia

Linha temporal.

==================================================
GRÁFICO 3
==================================================

Status dos Pedidos

Pizza ou Donut.

==================================================
GRÁFICO 4
==================================================

Formas de Pagamento

PIX

CRÉDITO

DÉBITO

==================================================
CLIENTES
==================================================

Ranking:

Top Clientes

Exibir:

Nome

Quantidade Pedidos

Valor Comprado

Ticket Médio

==================================================
PRODUTOS
==================================================

Ranking:

Produtos Mais Vendidos

Exibir:

Produto

Quantidade Vendida

Valor Gerado

==================================================
ADICIONAIS
==================================================

Ranking:

Adicionais Mais Vendidos

Quantidade

Receita

==================================================
EXPORTAÇÃO EXCEL
==================================================

Adicionar exportação.

Formatos:

XLSX

CSV

==================================================
EXPORTAÇÃO PEDIDOS
==================================================

Número

Data

Cliente

Telefone

Forma Pagamento

Status

Subtotal

Frete

Total

==================================================
EXPORTAÇÃO CLIENTES
==================================================

Nome

Email

Telefone

Pedidos

Valor Comprado

==================================================
EXPORTAÇÃO PRODUTOS
==================================================

Nome

Quantidade Vendida

Receita

==================================================
PERMISSÕES
==================================================

Somente ADMIN pode acessar:

/admin/operations

/admin/reports

==================================================
PERFORMANCE
==================================================

Utilizar:

React Query

Paginação

Memoização

Lazy Loading

==================================================
REALTIME
==================================================

Dashboard e Kanban devem refletir novas vendas em tempo real.

Múltiplos administradores podem visualizar simultaneamente.

==================================================
OBSERVABILIDADE
==================================================

Registrar em audit_logs:

Mudança de status

Cancelamentos

Reabertura de pedidos

Exportações realizadas

==================================================
OBJETIVO FINAL
==================================================

Entregar:

- Kanban estilo Trello
- Drag and Drop funcional
- Atualização em tempo real
- Dashboard gerencial
- Relatórios completos
- Gráficos
- SLA operacional
- Ranking de clientes
- Ranking de produtos
- Exportação Excel e CSV
- Integração total com histórico de status

  

Refinamento que eu adicionaria (nível produto vendável)

Acrescente este bloco ao final do Prompt 4:


==================================================
MULTILOJA READY
==================================================

Estruturar componentes, queries e serviços para futura evolução para múltiplas lojas.

Todos os filtros, relatórios e dashboards devem ser criados de forma desacoplada permitindo futuramente adicionar:

store_id

sem necessidade de refatoração completa.

Não implementar multiloja agora.

Apenas preparar arquitetura.


PROMPT 5 (WHATSAPP + AUTOMAÇÕES + EDGE FUNCTIONS + HARDENING FINAL)

Utilize toda a estrutura criada anteriormente:

- Supabase
- Auth
- Products
- Orders
- Order Status History
- Audit Logs
- Delivery Settings
- Dashboard
- Kanban
- Realtime

O objetivo deste prompt é implementar toda a camada de notificações da plataforma.

A arquitetura deve ser desacoplada para permitir troca futura do provedor WhatsApp.

==================================================
OBJETIVO
==================================================

Implementar:

- Integração WhatsApp
- Engine de notificações
- Configuração de templates
- Logs de envio
- Retry automático
- Edge Functions Supabase
- Configurações administrativas
- Observabilidade

==================================================
ARQUITETURA
==================================================

Toda comunicação deve passar por:

Notification Service

O restante da aplicação não deve chamar APIs de WhatsApp diretamente.

Fluxo:

Pedido

↓

Evento

↓

Notification Service

↓

Provider WhatsApp

==================================================
PROVEDOR PADRÃO
==================================================

Implementar integração preparada para:

Evolution API

Utilizar:

REST API

Token

Webhook

Toda configuração deve vir do banco.

Não deixar URLs fixas no código.

==================================================
TABELA SYSTEM_SETTINGS
==================================================

Caso não exista criar.

Campos:

id UUID

company_name TEXT

company_logo TEXT

primary_color TEXT

whatsapp_number TEXT

evolution_api_url TEXT

evolution_api_token TEXT

whatsapp_instance TEXT

business_hours TEXT

approval_template TEXT

delivery_template TEXT

created_at TIMESTAMP

updated_at TIMESTAMP

==================================================
CONFIGURAÇÕES ADMINISTRATIVAS
==================================================

Criar página:

/admin/integrations

Permitir configurar:

URL Evolution

Token

Instância

Telefone Empresa

Templates

Botão:

Testar Conexão

==================================================
VALIDAÇÃO CONEXÃO
==================================================

Executar chamada de verificação.

Exibir:

Conectado

Desconectado

Última verificação

==================================================
TABELA NOTIFICATION_EVENTS
==================================================

Criar tabela.

Campos:

id UUID

event_type TEXT

order_id UUID

payload JSONB

status TEXT

created_at TIMESTAMP

processed_at TIMESTAMP

==================================================
TABELA NOTIFICATION_LOGS
==================================================

Criar tabela.

Campos:

id UUID

order_id UUID

customer_phone TEXT

provider TEXT

message_type TEXT

message_body TEXT

status TEXT

provider_response JSONB

retry_count INTEGER

created_at TIMESTAMP

sent_at TIMESTAMP

==================================================
EVENTOS SUPORTADOS
==================================================

ORDER_APPROVED

ORDER_IN_PREPARATION

ORDER_OUT_FOR_DELIVERY

ORDER_DELIVERED

ORDER_CANCELLED

==================================================
TRIGGERS DE EVENTO
==================================================

Criar mecanismo automático.

Quando status mudar para:

APROVADO

Gerar:

ORDER_APPROVED

==================================================

Quando status mudar para:

EM_PREPARO

Gerar:

ORDER_IN_PREPARATION

==================================================

Quando status mudar para:

SAIU_PARA_ENTREGA

Gerar:

ORDER_OUT_FOR_DELIVERY

==================================================

Quando status mudar para:

ENTREGUE

Gerar:

ORDER_DELIVERED

==================================================

Quando status mudar para:

CANCELADO

Gerar:

ORDER_CANCELLED

==================================================
EDGE FUNCTIONS
==================================================

Criar Edge Functions Supabase.

Funções:

send-order-approved

send-order-preparation

send-order-out-for-delivery

send-order-delivered

send-order-cancelled

==================================================
PROCESSAMENTO
==================================================

Fluxo:

Status alterado

↓

Evento criado

↓

Edge Function dispara

↓

Envia WhatsApp

↓

Grava log

↓

Atualiza status evento

==================================================
PROTEÇÃO CONTRA DUPLICIDADE
==================================================

Garantir idempotência.

Nunca enviar a mesma mensagem duas vezes para o mesmo evento.

Mesmo se:

- usuário atualizar página
- realtime reconectar
- edge function executar novamente

==================================================
RETRY AUTOMÁTICO
==================================================

Caso envio falhe:

Nova tentativa após:

1 minuto

5 minutos

15 minutos

30 minutos

Máximo:

4 tentativas

==================================================
APÓS ÚLTIMA FALHA
==================================================

Marcar:

FAILED

Registrar resposta do provedor.

==================================================
TEMPLATES DE MENSAGEM
==================================================

Administráveis pelo painel.

Utilizar placeholders.

==================================================
TEMPLATE APROVAÇÃO
==================================================

Exemplo:

Olá {{customer_name}}.

Seu pedido #{{order_number}} foi aprovado.

Valor total: R$ {{total}}

Forma de pagamento: {{payment_method}}

==================================================
TEMPLATE PREPARO
==================================================

Olá {{customer_name}}.

Seu pedido #{{order_number}} está em preparo.

==================================================
TEMPLATE ENTREGA
==================================================

Olá {{customer_name}}.

Seu pedido #{{order_number}} saiu para entrega.

==================================================
TEMPLATE ENTREGUE
==================================================

Olá {{customer_name}}.

Seu pedido #{{order_number}} foi entregue.

Obrigado pela preferência.

==================================================
TEMPLATE CANCELADO
==================================================

Olá {{customer_name}}.

Seu pedido #{{order_number}} foi cancelado.

Em caso de dúvidas entre em contato conosco.

==================================================
LOGS ADMINISTRATIVOS
==================================================

Criar página:

/admin/notifications

Exibir:

Pedido

Cliente

Telefone

Tipo

Status

Data envio

Tentativas

==================================================
FILTROS
==================================================

Período

Tipo Evento

Status

Telefone

Número Pedido

==================================================
DETALHE DA MENSAGEM
==================================================

Permitir visualizar:

Mensagem enviada

Resposta API

Data envio

Tentativas

==================================================
INDICADORES
==================================================

Criar cards.

Mensagens enviadas

Mensagens entregues

Mensagens pendentes

Mensagens com erro

Taxa de sucesso

==================================================
AUDITORIA
==================================================

Registrar em audit_logs:

Alteração de templates

Mudança de integração

Troca de token

Disparo manual

Reenvio manual

==================================================
REENVIO MANUAL
==================================================

Administrador pode abrir log.

Botão:

Reenviar mensagem

Registrar auditoria.

==================================================
SEGURANÇA
==================================================

Nunca expor:

Token

Secrets

URLs internas

Utilizar:

Supabase Secrets

Environment Variables

==================================================
MONITORAMENTO
==================================================

Toda falha deve registrar:

Evento

Pedido

Status

Erro

Resposta do provedor

Timestamp

==================================================
PRODUÇÃO
==================================================

Preparar arquitetura para futura substituição de:

Evolution API

por:

Meta Cloud API

sem alterar regras de negócio.

Utilizar padrão Provider Adapter.

==================================================
OBJETIVO FINAL
==================================================

Entregar:

- Integração WhatsApp desacoplada
- Notification Service
- Edge Functions
- Logs completos
- Templates configuráveis
- Retry automático
- Idempotência
- Auditoria
- Painel administrativo
- Pronto para Evolution API e futura Meta Cloud API


Interações com o Lovable: https://pedido-perfeito-order-orbit.lovable.app/

> Crie uma estrutura base completa de uma aplicação SaaS de Cardápio Digital para Delivery

> Crie um (CARDÁPIO DIGITAL + CHECKOUT + EXPERI~ENCIA DO CLIENTE)

> Adicione um segredo de webhook seguro e configure os callbacks de status de entrega da Evolution API, para que eu possa acompanhar quando as mensagens de WhatsApp chegam aos clientes.

> Adicionar suporte a modelos de metadados

> Adicione uma funcionalidade no aplicativo que permita aos administradores inserir o nome de um modelo da Meta e detalhes de um pedido de exemplo; o sistema utilizará um modelo para verificar se os espaços reservados (placeholders) correspondem e sugerir correções por meio do AI Gateway.

> Crie uma conta admin real no Supabase e abra o /admin para confirmar as telas de produtos, pedidos e notificações.

> Testar fluxos de notificação

> 

> Resultado Final no LOVABLE:

><img width="1244" height="596" alt="jpg 1" src="https://github.com/user-attachments/assets/e5415771-60fd-475d-bf56-a2e82f698f27" />
> <img width="1294" height="599" alt="img 2" src="https://github.com/user-attachments/assets/15e2c7b5-cc4f-4722-9c3e-5c7ea76cb7cb" />
><img width="1272" height="592" alt="img 3" src="https://github.com/user-attachments/assets/05b552c7-f186-418e-8a34-c827ff151197" />

# 🍕 Cardápio Digital para Delivery

Sistema web de gerenciamento de pedidos para pizzarias e pequenos restaurantes, composto por uma área pública para clientes realizarem pedidos e uma área administrativa para controle operacional, gestão de entregas, acompanhamento de pedidos e análise de resultados.

## 🚀 Funcionalidades

### 👨‍🍳 Área do Cliente

#### 📋 Cardápio Digital
- Visualização dos produtos disponíveis.
- Busca por nome, ingredientes ou descrição.
- Exibição de:
  - Foto do produto
  - Nome
  - Descrição
  - Preço
- Interface responsiva para desktop e dispositivos móveis.

#### ➕ Personalização de Produtos
- Seleção de adicionais vinculados ao produto.
- Cálculo automático do valor conforme os itens selecionados.
- Controle de quantidade por produto.

#### 🛒 Carrinho de Compras
- Adicionar e remover produtos.
- Alterar quantidades.
- Cálculo automático de subtotal.
- Persistência do carrinho durante a navegação.

#### 👤 Cadastro do Cliente
Cadastro obrigatório para finalização dos pedidos contendo:

- Nome completo
- E-mail
- Telefone celular
- CEP

Validações implementadas:

- Nome somente com letras e espaços.
- Telefone com 11 dígitos.
- CEP com 8 dígitos.
- E-mail com formato válido.

#### 🚚 Entrega e Frete
- Validação automática da área de atendimento através do CEP.
- Cálculo automático do frete.
- Suporte a frete grátis.
- Bloqueio de pedidos fora da área de entrega.

#### 💳 Formas de Pagamento
- PIX
- Cartão de Crédito
- Cartão de Débito

#### 📦 Acompanhamento de Pedido
Visualização do status do pedido em tempo real:

- Novo Pedido
- Aprovado
- Em Preparo
- Saiu para Entrega
- Entregue
- Cancelado

Além disso, o cliente pode consultar o histórico completo de movimentação do pedido.

---

## 👨‍💼 Área Administrativa

### 📊 Dashboard Operacional
Painel com informações em tempo real:

- Pedidos do dia
- Pedidos pendentes
- Pedidos em preparo
- Pedidos entregues
- Pedidos cancelados
- Faturamento diário
- Ticket médio
- Últimos pedidos recebidos

---

### 🍕 Gestão de Produtos

Cadastro e gerenciamento de produtos:

- Nome
- Descrição
- Preço
- Imagem
- Status ativo/inativo

Funcionalidades:

- Criar produto
- Editar produto
- Desativar produto
- Soft Delete
- Upload de imagens

---

### ➕ Gestão de Adicionais

Cadastro de complementos para os produtos:

Exemplos:

- Catupiry
- Cheddar
- Bacon
- Queijo Extra
- Borda Recheada

Funcionalidades:

- Cadastro de adicionais
- Edição de adicionais
- Ativação e desativação
- Associação entre produtos e adicionais

---

### 📦 Gestão de Pedidos

Controle completo dos pedidos realizados.

Filtros disponíveis:

- Número do pedido
- Cliente
- Telefone
- Data
- Status
- Forma de pagamento

Cada pedido apresenta:

- Dados do cliente
- Itens do pedido
- Adicionais selecionados
- Valor total
- Forma de pagamento
- Histórico de movimentações

---

## 📌 Kanban Operacional

Painel visual para gerenciamento do fluxo de produção e entrega.

### Etapas

- Novo Pedido
- Aprovado
- Em Preparo
- Saiu para Entrega
- Entregue
- Cancelado

### Recursos

- Drag and Drop
- Atualização em tempo real
- Contadores por etapa
- Valor financeiro por coluna
- Controle de SLA operacional
- Histórico de movimentação completo

---

## 🚚 Configuração de Delivery

Configurações centralizadas da operação logística:

- CEP da loja
- Faixa de CEP atendida
- Valor de frete
- Frete grátis

---

## 👥 Gestão de Clientes

Consulta e análise dos clientes cadastrados:

- Dados cadastrais
- Quantidade de pedidos
- Valor total comprado
- Ticket médio
- Última compra realizada

---

## 📈 Relatórios e Analytics

### Indicadores Financeiros

- Faturamento
- Ticket médio
- Receita de frete
- Taxa de cancelamento

### Indicadores Operacionais

- Tempo médio de aprovação
- Tempo médio de preparo
- Tempo médio de entrega
- Tempo médio total do pedido

### Rankings

#### Produtos Mais Vendidos
- Quantidade vendida
- Receita gerada

#### Adicionais Mais Vendidos
- Quantidade vendida
- Receita gerada

#### Melhores Clientes
- Quantidade de pedidos
- Total gasto
- Ticket médio

### Exportação

- Excel (.xlsx)
- CSV

---

## 💬 Integração WhatsApp

Automação de comunicação com clientes.

Mensagens automáticas para:

- Pedido aprovado
- Pedido em preparo
- Pedido saiu para entrega
- Pedido entregue
- Pedido cancelado

### Recursos

- Templates personalizáveis
- Logs de envio
- Reenvio manual
- Controle de falhas
- Histórico de notificações
- Integração preparada para Evolution API
- Arquitetura compatível com Meta Cloud API

---

## 🔐 Segurança

### Autenticação
- Supabase Authentication
- Controle de perfis ADMIN e CLIENTE

### Controle de Acesso
- Row Level Security (RLS)
- Proteção de rotas administrativas

### Auditoria
Registro completo de:

- Alterações de produtos
- Alterações de pedidos
- Configurações do sistema
- Integrações
- Notificações

### Histórico de Status
Todas as mudanças de status dos pedidos são registradas para rastreabilidade e geração de métricas operacionais.

---

## 🛠️ Stack Tecnológica

### Frontend
- React
- TypeScript
- Vite
- TailwindCSS
- shadcn/ui
- React Query
- React Hook Form
- Zod

### Backend
- Supabase
- PostgreSQL
- Row Level Security (RLS)
- Supabase Realtime
- Supabase Storage
- Edge Functions

### Integrações
- Evolution API (WhatsApp)
- Exportação Excel e CSV

---

## 🎯 Objetivo do Projeto

Fornecer uma solução moderna para gestão de delivery, permitindo que estabelecimentos realizem vendas online, acompanhem pedidos em tempo real, automatizem comunicações com clientes e obtenham indicadores operacionais para tomada de decisão.






