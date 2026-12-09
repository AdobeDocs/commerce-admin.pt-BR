---
title: Códigos de cupom
description: Saiba como usar códigos de cupons com regras de preço de carrinho para aplicar um desconto quando um conjunto de condições é atendido.
exl-id: 4f2e6203-0de2-44eb-a5f7-edd7b5f714d1
feature: Merchandising, Price Rules, Shopping Cart
TQID: 'https://experienceleague.adobe.com/axmELQfcYT3VH7GBKMh-Z3xdN1v6eROpIp9FDYb6zBg'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5520579-b31f-4df7-9281-f0d9f91e2edc
    internal-label: Customer engagement
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: fe1b5eaa3b540d86c6657616eaa7d16accb9116e
workflow-type: tm+mt
source-wordcount: '2736'
ht-degree: 0%
---
# Códigos de cupom

Os códigos de cupons são usados com [regras de preço do carrinho](price-rules-cart.md) para aplicar um desconto quando um conjunto de condições é atendido. Por exemplo, um código de cupom pode ser criado para um grupo de clientes específico ou para qualquer pessoa que faça uma compra acima de um determinado valor. Para aplicar o cupom a uma compra, o cliente pode inserir o código do cupom no carrinho ou possivelmente na caixa registradora da sua loja _brick and mortar_. Estas são algumas das maneiras de usar cupons na loja:

- Cupons de email para clientes
- Produzir cupons impressos
- Criar cupons na loja para usuários móveis

Os códigos de cupom podem ser enviados por email ou incluídos em boletins informativos, catálogos e anúncios. A lista de códigos de cupom pode ser exportada e enviada para uma impressora comercial. Você também pode criar cupons na loja com um código de resposta rápida que os compradores podem digitalizar com seus smartphones. O código QR pode ser vinculado a uma página em seu site com mais informações sobre a promoção.

A partir do Commerce 2.4.7, os compradores podem aplicar vários cupons a um carrinho. Os comerciantes também podem aplicar vários cupons usando a assistência para compras.

>[!NOTE]
>
>As regras de preço do carrinho com a mesma prioridade não resultam em um desconto combinado. Cada regra (cupom) é aplicada separadamente aos produtos correspondentes, um por um, de acordo com a ID da regra de preço do carrinho no banco de dados. Para controlar a ordem em que os descontos são aplicados, a Adobe recomenda definir uma prioridade diferente para cada regra de preço de carrinho adicionada.

## Configurar códigos de cupom

>[!BEGINSHADEBOX]

Por padrão, o Commerce suporta dois métodos para criar códigos de cupom:

1. Criação de um único código de cupom específico
1. Gerando vários códigos de cupom _aleatórios_

Se você já tiver uma lista de códigos de cupom que deseja importar e associar a uma regra de preço de carrinho, considere usar uma extensão do [Commerce Marketplace](https://marketplace.magento.com/).

>[!ENDSHADEBOX]

O comprimento e o formato dos códigos de cupom gerados automaticamente são controlados pela configuração. Os caracteres podem ser definidos como todos os números, todas as letras ou uma combinação. Você pode inserir um traço em intervalos definidos para facilitar a leitura e adicionar um prefixo e um sufixo para associar o código a uma campanha ou iniciativa específica.

1. Na barra lateral _Admin_, vá para **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. No painel esquerdo, expanda **[!UICONTROL Customers]** e escolha **[!UICONTROL Promotions]**.

   ![Configuração de clientes - códigos de cupom específicos gerados automaticamente](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. Expanda a seção **[!UICONTROL Auto Generated Specific Coupon Codes]**.

   ![Configuração de clientes - códigos de cupom específicos gerados automaticamente](../configuration-reference/customers/assets/promotions-auto-generated-specific-coupon-codes.png){width="600" zoomable="yes"}

1. Insira o **[!UICONTROL Code Length]**, incluindo prefixo, sufixo e separadores.

1. Defina o **[!UICONTROL Code Format]** como um dos seguintes:

   - `Alphanumeric`
   - `Alphabetical`
   - `Numeric`

1. Para **[!UICONTROL Code Prefix]**, insira o valor que você deseja que apareça no início de todos os códigos de cupom.

1. Para **[!UICONTROL Code Suffix]**, insira o valor que você deseja que apareça no final de todos os códigos de cupom.

1. Para **[!UICONTROL Dash Every X Characters]**, insira o número de caracteres entre cada traço.

   Os códigos de cupom com diferentes padrões de traço são considerados códigos diferentes, mesmo se os números forem os mesmos.

1. Quando terminar, clique em **[!UICONTROL Save Config]**.

## Criar cupons

>[!NOTE]
>
>[!BADGE Somente PaaS]{type=Informative url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."} Antes de criar cupons, use o comando `bin/magento cron:run` para verificar se o cron está em execução. Consulte [Executar cron a partir da linha de comando](https://experienceleague.adobe.com/pt-br/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs#run-cron-from-the-command-line) no _Guia de Configuração_ para obter mais informações.

### Método 1: criar um cupom específico

1. Siga as instruções para criar uma [regra de preço do carrinho](price-rules-cart.md).

1. Na seção **[!UICONTROL Rule Information]**, defina **[!UICONTROL Coupon]** como `Specific Coupon`.

1. Insira um **[!UICONTROL Coupon Code]** para ser usado com a promoção.

   O formato do código (numérico, alfanumérico ou alfabético) é determinado pela [configuração](#configure-coupon-codes).

1. Para limitar o número de vezes que o cupom pode ser usado, faça o seguinte:

   - Insira o número de **[!UICONTROL Uses per Coupon]**.
   - Insira o número de **[!UICONTROL Uses per Customer]**.

   Para uso ilimitado, deixe esses campos em branco.

   ![Regra de preço do carrinho - informações do cupom](./assets/coupon-info.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >Se houver uso simultâneo do mesmo cupom por vários clientes ao mesmo tempo, é possível que o limite de uso definido seja excedido devido ao processamento atrasado do cupom.

1. Para tornar o cupom válido por um período de tempo, faça o seguinte:

   - ![Magento Open Source](../assets/open-source.svg) (somente Magento Open Source) Conclua as datas **De** e **Até**. Para selecionar a data, clique no ícone **Calendário** (![Ícone de calendário](../assets/icon-calendar.png)) ao lado de cada campo. Se você deixar o intervalo de datas vazio, a regra não expirará.

   - ![Adobe Commerce](../assets/adobe-logo.svg) (somente Adobe Commerce) Siga um destes procedimentos:

     **Opção 1:** agendar uma nova atualização

     - Clique em **[!UICONTROL Schedule New Update]** no canto superior direito da página.

       ![Atualização do Calendário](./assets/coupon-schedule-new-update.png){width="600" zoomable="yes"}

     - Insira o **[!UICONTROL Update Name]** e **[!UICONTROL Description]**.

     - Escolha a **Data de Início** e **[!UICONTROL End Date]** no Calendário ( ![Ícone de Calendário](../assets/icon-calendar.png) ). Se você deixar o intervalo de datas vazio, a regra não expirará.

     - Quando terminar, clique em **[!UICONTROL Save]**.

       ![Regra de preço do carrinho - alteração agendada](./assets/coupon-scheduled-change.png){width="600" zoomable="yes"}

     **Opção 2:** Atribuir a uma atualização existente:

     - Selecione **[!UICONTROL Assign to Another Update]**.

     - Localize a atualização na lista e clique em **[!UICONTROL Select]**.

1. Conclua a [regra de preço do carrinho](price-rules-cart.md) conforme necessário.

### Método 2: Gerar um lote de cupons

A geração de cupons de desconto é uma operação assíncrona, executada em segundo plano para que você possa continuar trabalhando no Administrador sem esperar a conclusão da operação. O sistema exibe uma mensagem quando a tarefa é concluída.

1. Siga as instruções para criar uma [regra de preço do carrinho](price-rules-cart.md).

1. Em **[!UICONTROL Coupon Code]**, marque a caixa de seleção **[!UICONTROL Use Auto Generation]**.

1. Para limitar o número de vezes que cada cliente pode usar o cupom, insira o número de **[!UICONTROL Uses per Customer]**.

   ![Regra de preço do carrinho - gerar cupons numerados automaticamente](./assets/coupon-auto.png){width="600" zoomable="yes"}

   >[!NOTE]
   >
   >Se houver uso simultâneo do mesmo cupom por vários clientes ao mesmo tempo, é possível que o limite de uso definido seja excedido devido ao processamento atrasado do cupom.

1. Role para baixo e expanda ![Seletor de expansão](../assets/icon-display-expand.png) a seção **[!UICONTROL Manage Coupon Codes]** e faça o seguinte:

   ![Regra de preço do carrinho - gerenciar códigos de cupom](./assets/manage-coupon-codes.png){width="600" zoomable="yes"}

   - Para **[!UICONTROL Coupons Qty]**, insira o número de cupons que você deseja gerar.

   - Insira o **[!UICONTROL Code Length]**, sem incluir prefixo, sufixo ou separadores.

   - Defina o **[!UICONTROL Code Format]** como um dos seguintes:

     - `Alphanumeric`
     - `Alphabetical`
     - `Numeric`

   - (Opcional) Digite um **[!UICONTROL Code Prefix]** para ser adicionado ao início do código.

   - (Opcional) Digite um **[!UICONTROL Code Suffix]** para ser adicionado ao final do código.

   - (Opcional) Para **[!UICONTROL Dash Every X Characters]**, insira o número de caracteres entre cada traço. Por exemplo, se o código tiver 12 caracteres e houver um traço a cada quatro caracteres, ele terá a aparência de `xxxx-xxxx-xxxx`. Os traços facilitam a leitura e a inserção dos códigos.

1. Quando terminar, clique em **[!UICONTROL Generate]**.

   O sistema exibe `Message is added to queue, wait to get your coupons soon`.

   Após a conclusão do trabalho cron, a lista de códigos gerados é exibida.

   | Campo | Descrição |
   |-------------|-------------|
   | [!UICONTROL Coupon Code] | Um código exclusivo de cupom que foi criado e pode ser usado para receber condições especiais. |
   | [!UICONTROL Created] | A data em que o código do cupom foi criado. |
   | [!UICONTROL Used] | Indica se o cupom foi usado. |
   | [!UICONTROL Times Used] | Indica quantas vezes o código do cupom foi usado. |

   {style="table-layout:auto"}

Você pode exportar códigos de cupom para um arquivo CSV ou XML do Excel selecionando o formato do arquivo e clicando em **[!UICONTROL Export]**.

Para excluir códigos de cupom, selecione um ou mais códigos na lista. Select `Delete` no seletor **[!UICONTROL Actions]** e clique em **[!UICONTROL Submit]**.

### Método 3: códigos de cupom personalizados

[!BADGE Somente SaaS]{type=Positive url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplicável somente a projetos do Adobe Commerce as a Cloud Service e do Adobe Commerce Optimizer (infraestrutura SaaS gerenciada pela Adobe)."}

Depois de criar uma [regra de preço do carrinho](price-rules-cart.md), você pode adicionar manualmente códigos de cupom personalizados à regra.

1. Na barra lateral _Admin_, vá para **[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**&#x200B;e selecione a regra à qual deseja adicionar códigos de cupom personalizados.

1. Expanda a seção **[!UICONTROL Manage Coupon Codes]** e clique em **[!UICONTROL Add Custom Coupon]**.

   A grade inclui uma coluna **[!UICONTROL Expiration]** que mostra a data de vencimento de cada cupom no fuso horário do armazenamento. É possível filtrar e classificar a grade por essa coluna.

   ![códigos de cupom personalizados](./assets/custom-coupon-codes.png){width="600" zoomable="yes"}

1. Na caixa de diálogo **[!UICONTROL Add Custom Coupon]**, insira o código do cupom que deseja usar para a regra de preço do carrinho.

1. (Opcional) Se **[!UICONTROL Use individual coupon expiration dates]** estiver habilitado para a regra, use o _Calendário_ (![Ícone de Calendário](../assets/icon-calendar.png)) para escolher um **[!UICONTROL Expiration Date]** para o cupom. A data e a hora estão no fuso horário da loja. Deixe o campo vazio para um cupom sem sua própria data de expiração.

1. Clique em **[!UICONTROL Save]**.

   ![adicionar códigos de cupom](./assets/add-custom-coupon.png){width="600" zoomable="yes"}

1. Clique em **[!UICONTROL Save]** para atualizar a regra de preço do carrinho.

Para excluir códigos de cupom personalizados, selecione os códigos a serem excluídos na grade e selecione **[!UICONTROL Delete]** no seletor **[!UICONTROL Actions]**.

Para editar códigos de cupom personalizados, alterar suas datas de vencimento ou ver detalhes de uso, clique em **[!UICONTROL Edit]** na coluna **[!UICONTROL Actions]**.

<InlineAlert variant="info" slots="text"/>

O código do cupom principal que pertence à regra de preço do carrinho não pode ser editado ou excluído.

![editar códigos de cupom](./assets/edit-coupon-code.png){width="600" zoomable="yes"}

Quando você exporta códigos de cupom, o arquivo inclui uma coluna `Expiration (UTC)` com a data de expiração de cada cupom em UTC.

#### Datas de expiração do cupom

Por padrão, todos os códigos de cupom de uma regra de preço de carrinho expiram na data **[!UICONTROL To]** da regra. Para finalizar códigos de cupom personalizados individuais em momentos diferentes (por exemplo, um código para uma campanha de email que termina antes de um código para redes sociais), ative **[!UICONTROL Use individual coupon expiration dates]** nas [configurações de regra](price-rules-cart-create.md#step-1-add-a-rule). Esta opção está disponível para regras com **[!UICONTROL Coupon]** definido como `Specific Coupon` e **[!UICONTROL Use Auto Generation]** desativado.

![Usar datas de vencimento de cupom individual](./assets/price-rule-cart-coupon-settings-ee.png){width="600" zoomable="yes"}

Quando a opção estiver ativada:

- Cada código de cupom personalizado para de funcionar na sua própria data de expiração ou na data **[!UICONTROL To]** da regra, o que ocorrer primeiro. Uma data de expiração posterior à data **[!UICONTROL To]** da regra não tem efeito.
- Um código de cupom sem uma data de expiração segue as datas **[!UICONTROL From]** e **[!UICONTROL To]** da regra.
- Não é possível salvar datas de expiração no passado.
- O código de cupom principal da regra não tem sua própria data de expiração.

Quando a opção está desativada, as datas de expiração do cupom são armazenadas, mas não são aplicadas, e todos os códigos de cupom seguem as datas da regra.

#### Importação em massa de códigos de cupom personalizados

Se você tiver uma lista de códigos de cupom predefinidos, poderá anexá-los à regra de preço do carrinho de um arquivo CSV em vez de adicionar cada código individualmente. O arquivo CSV pode consistir em uma única coluna com os códigos de cupom ou incluir uma data de expiração opcional para cada código.

1. Na barra lateral _Admin_, vá para **[!UICONTROL Marketing]** > _[!UICONTROL Promotions]_>**[!UICONTROL Cart Price Rules]**&#x200B;e selecione a regra para a qual deseja importar códigos de cupom personalizados.

1. Expanda a seção **[!UICONTROL Manage Coupon Codes]** e clique em **[!UICONTROL Import]**.

   >[!NOTE]
   >
   >O botão **[!UICONTROL Import]** está disponível nas regras de preço do carrinho salvas com **[!UICONTROL Coupon]** definido como `Specific Coupon` e **[!UICONTROL Use Auto Generation]** desativado.

1. Na caixa de diálogo **[!UICONTROL Import Coupons]**, clique em **[!UICONTROL Choose File]** e selecione o arquivo CSV que contém os códigos de cupom que você deseja importar.

   O arquivo CSV deve atender aos seguintes requisitos:

   | Requisito | Valor |
   |-------------|-------|
   | Máximo de códigos por arquivo | 1,000 |
   | Tamanho máximo do arquivo | 512 KB |
   | Comprimento máximo do código | 255 caracteres por código |
   | Códigos duplicados | Não permitido no mesmo arquivo |

   {style="table-layout:auto"}

   Para definir datas de expiração, adicione uma linha de cabeçalho com uma coluna `code` e uma coluna `expiration_date`. Um arquivo com mais de uma coluna deve incluir uma linha de cabeçalho. Outras colunas são ignoradas.

   | Coluna | Descrição |
   |--------|-------------|
   | `code` | Obrigatório. O código do cupom. |
   | `expiration_date` | Opcional. A data de expiração em UTC, no formato `YYYY-MM-DD` ou `YYYY-MM-DD HH:MM:SS`. Uma data sem hora expira no final desse dia (`23:59:59` UTC). Deixe o valor vazio para um cupom sem sua própria data de expiração. |

   {style="table-layout:auto"}

   Exemplo:

   ```csv
   code,expiration_date
   NEWSLETTER10,2027-04-15
   INFLUENCER10,2027-04-30 18:00:00
   VIP10,
   ```

   >[!NOTE]
   >
   >As datas de expiração são aplicadas somente quando **[!UICONTROL Use individual coupon expiration dates]** está habilitado para a regra. Quando a opção estiver desativada, as datas são importadas, mas não são aplicadas, e o resultado da importação exibe um aviso.
   >
   >Linhas com uma data no passado não são importadas e são relatadas como inválidas. Linhas com um formato de data inválido também não são importadas. Os códigos que já existem são ignorados e suas datas de expiração não são atualizadas.

   Depois que o arquivo for selecionado, a caixa de diálogo exibirá uma **[!UICONTROL Preview]** que mostra o número de códigos prontos para importação e uma amostra dos primeiros códigos do arquivo.

   ![Caixa de diálogo Importar cupons](./assets/import-custom-coupons.png){width="600" zoomable="yes"}

1. Clique em **[!UICONTROL Import]**. A caixa de diálogo exibe um resumo com o número de códigos em fila para importação e uma lista de todos os códigos existentes que foram ignorados.

   ![Resultado da importação de cupons](./assets/import-coupons-result.png){width="600" zoomable="yes"}

Para monitorar o progresso e os resultados detalhados da importação, clique em **[!UICONTROL View progress in Bulk Actions Log]** ou vá para **[!UICONTROL System]** > _[!UICONTROL Action Log]_>**[!UICONTROL Bulk Actions]**. Cada importação aparece como uma única entrada no **[!UICONTROL Bulk Actions]**&#x200B;e selecione uma entrada.

## Relatório de cupons

O relatório _Cupons_ agrega dados de cada cupom usado durante um intervalo de datas específico. Como os cupons são aplicados a partir do carrinho de compras, o relatório inclui dados de todos os cupons resgatados, independentemente do [status do pedido](../stores-purchase/order-status.md). Como resultado, o relatório pode incluir os totais projetados e reais. O relatório pode ser filtrado por uma exibição de loja específica, período de tempo, status do pedido e regra de preço do carrinho.

No exemplo a seguir, o código de cupom &quot;H20&quot; foi usado por dois clientes. Um dos pedidos é faturado, mas o outro ainda está _pendente_. As colunas Subtotal de Vendas projetado, Desconto de Vendas e Total de Vendas mostram os valores agregados de ambas as ordens, mas somente a ordem faturada real aparece nas colunas Subtotal, Desconto e Total. Cada linha no relatório representa uma promoção de cupom única.

![Relatório de cupons](./assets/reports-coupons.png){width="600" zoomable="yes"}

### Executar o relatório

1. Na barra lateral _Admin_, vá para **[!UICONTROL Reports]** > _[!UICONTROL Sales]_>**[!UICONTROL Coupons]**.

1. Se você tiver várias exibições de loja, defina **[!DNL Store View]** no canto superior esquerdo para estabelecer o escopo do relatório.

1. Para atualizar as [estatísticas](../getting-started/sales-reports.md#refresh-statistics) de vendas do dia, clique na mensagem _Última Atualização_ na parte superior do espaço de trabalho.

   Em seguida, clique para marcar a caixa de seleção **[!UICONTROL Coupons]** e clique em **[!UICONTROL Refresh]**.

   ![Relatório de cupons - atualizar estatísticas](./assets/reports-coupons-refresh-statistics.png){width="600" zoomable="yes"}

1. Para filtrar os dados, faça o seguinte:

   ![Relatório de cupom - filtros](./assets/reports-coupons-filters.png){width="600" zoomable="yes"}

   - Defina **[!UICONTROL Date Used]** como um dos seguintes:

     - `Order Created`
     - `Order Updated`

     O relatório _Pedido atualizado_ é criado em tempo real e não requer atualização.

   - Para definir o período coberto pelo relatório, defina **[!UICONTROL Period]** como um dos seguintes:

     - `Day`
     - `Month`
     - `Year`

   - Para definir o intervalo de datas do relatório, insira as datas **De** e **Até** no formato D/M/AA.

   - Para imprimir um relatório para um [status do pedido](../stores-purchase/order-status.md) específico, defina **[!UICONTROL Order Status]** como `Specified` e escolha o status do pedido na lista.

   - Para omitir linhas sem dados do relatório, defina **[!UICONTROL Empty Rows]** como `No`.

   - Para definir a atividade de cupom incluída no relatório, siga um destes procedimentos:

     - Para incluir todas as atividades de cupom de todas as regras de preço, defina **[!UICONTROL Cart Price Rule]** como `Any`.
     - Para incluir apenas a atividade relacionada a uma regra de preço específica, defina **[!UICONTROL Cart Price Rule]** como `Specified` e selecione a regra de preço do carrinho na lista.

1. Quando estiver pronto para executar o relatório, clique em **[!UICONTROL Show Report]**.

   O relatório é exibido na parte inferior da página.

### Opções de filtro

| Campo | Descrição |
|--- |--- |
| [!UICONTROL Date Used] | Identifica o campo de data usado como base do relatório. Opções:<br/>**[!UICONTROL Order Created]**: gera o relatório com base na data em que o pedido foi feito pelo cliente. Para garantir que os dados mais atuais sejam incluídos, clique no link da mensagem para atualizar as estatísticas.<br/>**[!UICONTROL Order Updated]**: gera o relatório com base na data em que os pedidos foram atualizados pela última vez. Esse relatório usa dados em tempo real e não requer a atualização de estatísticas. |
| [!UICONTROL Period] | Determina o tipo de intervalo de datas usado para o relatório. Opções: `Day` / `Month` / `Year` |
| [!UICONTROL From] | Indica a primeira data no intervalo de dados de pedido que está incluído no relatório. |
| [!UICONTROL To] | Indica a última data no intervalo de dados de pedido que está incluído no relatório. |
| [!UICONTROL Order Status] | Filtra o relatório por status de pedido. O relatório pode ser gerado para todos os pedidos ou pode ser limitado a um status de pedido específico. Opções: <br/>**[!UICONTROL Any]**: inclui todas as ordens independentemente do status.<br/>**[!UICONTROL Specified]**: Inclui somente pedidos com o status especificado. Os pedidos cancelados não são incluídos no relatório. |
| [!UICONTROL Empty Rows] | Determina se o relatório inclui linhas de dados vazios que possam ser recuperadas. Opções: `Yes` / `No` |
| [!UICONTROL Cart Price Rules] | Determina quais promoções de cupom são incluídas no relatório. Opções:<br/>**[!UICONTROL Any]**: inclui informações de ordem para qualquer promoção de cupom que foi usada durante o intervalo de datas especificado.<br/>**[!UICONTROL Specified]**: inclui apenas informações de ordem para a promoção de cupom selecionada durante o intervalo de datas especificado. |

{style="table-layout:auto"}

### Colunas do relatório

| Coluna | Descrição |
|--- |--- |
| [!UICONTROL Interval] | Indica o intervalo de datas de uso do cupom a ser incluído no relatório. O intervalo pode ser um dia, mês ou ano específico ou um intervalo de datas. A data do intervalo é formatada como nos exemplos a seguir, de acordo com o valor definido na configuração **[!UICONTROL Period]**:<br/>`Day`: 21/6/19<br/>`Month`: 6/2019<br/>`Year`: 2019 |
| [!UICONTROL Coupon Code] | O Código de Desconto inserido pelos clientes no carrinho de compras para receber o desconto. |
| [!UICONTROL Price Rule] | O nome da regra de preço associada ao cupom. |
| [!UICONTROL Uses] | O número de vezes que o cupom foi usado durante o intervalo de datas especificado para o relatório. |
| [!UICONTROL Sales Subtotal] | O Subtotal projetado de todos os pedidos feitos com o cupom. <br/>O Subtotal de Vendas representa o Subtotal agregado de todas as ordens qualificadas e inclui `Pending` ordens de venda que ainda não foram faturadas. |
| [!UICONTROL Sales Discount] | O valor de Desconto projetado de todos os pedidos feitos com o cupom. <br/>O Desconto representa o valor de desconto agregado de todas as ordens qualificadas e inclui `Pending` ordens de venda que ainda não foram faturadas. |
| [!UICONTROL Sales Total] | O Total Geral projetado de todos os pedidos feitos com o cupom. O Total de Vendas inclui todas as taxas de remessa e manuseio, menos o valor do desconto. <br/>O Total de Vendas representa o valor total geral agregado de todas as ordens qualificadas e inclui `Pending` ordens de venda que ainda não foram faturadas. O valor inclui o Subtotal mais Entrega e Manuseio, menos o Desconto, mais Imposto. <br/> Calculado por: `((Subtotal + Shipping & Handling) - Discount) + Tax` |
| [!UICONTROL Subtotal] | O Subtotal agregado de todas as ordens faturadas que usaram o cupom. |
| [!UICONTROL Discount] | O Desconto agregado de todas as ordens faturadas que usaram o cupom. |
| [!UICONTROL Total] | O Total do Pedido agregado de todas as ordens faturadas que usaram o cupom. |

{style="table-layout:auto"}
