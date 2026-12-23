---
title: '[!UICONTROL Customers] > [!UICONTROL Wish List]'
description: Revise as configurações na página [!UICONTROL Customers] > [!UICONTROL Wish List] do Administrador do Commerce.
exl-id: 33ff428c-03e3-4698-a01e-f007b4e1688e
feature: Configuration, Customers, Storefront
TQID: 'https://experienceleague.adobe.com/Qtxe8KavYOeudVvJe1ojXj6ZStlNVeAtAUtZOkRox8E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 6a973605e6ddafea6237509e28d0b42b699d3355
workflow-type: tm+mt
source-wordcount: '288'
ht-degree: 3%
---
# [!UICONTROL Customers] > [!UICONTROL Wish List]

{{config}}

>[!NOTE]
>
>Uma lista de desejos permite que os clientes registrados criem suas próprias coleções de produtos que desejam comprar no futuro. As listas de desejos podem ser compartilhadas entre clientes.

## [!UICONTROL General Options]

![Opções gerais](./assets/wishlist-general-options.png)<!-- zoom -->

<!--[General Options](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Campo | [Escopo](../../getting-started/websites-stores-views.md#scope-settings) | Descrição |
|--- |--- |--- |
| [!UICONTROL Enabled] | Exibição da loja | Ativa o módulo da lista de desejos para sua loja. Opções: `Yes` / `No` |
| [!UICONTROL Show in Sidebar] | Exibição da loja | Especifica a visibilidade das listas de desejos na barra lateral. <br/>Opções: `Yes` / `No` |
| [!UICONTROL Allow Out-of-Stock Products in Wish Lists] | Site | ![Adobe Commerce](../../assets/adobe-logo.svg) (somente Adobe Commerce as a Cloud Service) Determina se os compradores podem adicionar produtos indisponíveis às listas de desejos. Essa configuração afeta somente o comportamento da lista de desejos. Isso não altera a visibilidade do catálogo nem a escalabilidade do produto. Opções: `Yes` / `No` |
| [!UICONTROL Enable Multiple Wish Lists] | Exibição da loja | ![Adobe Commerce](../../assets/adobe-logo.svg) (somente Adobe Commerce) Quando definido como `Yes`, permite que os clientes criem e mantenham várias listas de desejos. Opções: `Yes` / `No` |
| [!UICONTROL Number of Multiple Wish Lists] | Exibição da loja | ![Adobe Commerce](../../assets/adobe-logo.svg) (somente Adobe Commerce) Se várias listas de desejos estiverem habilitadas, o determinará o número máximo de listas de desejos que os clientes podem ter associado à sua conta. |

{style="table-layout:auto"}

## [!UICONTROL Share Options]

![Opções de Compartilhamento](./assets/wishlist-share-options.png)<!-- zoom -->

<!-- [Share Options](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Campo | [Escopo](../../getting-started/websites-stores-views.md#scope-settings) | Descrição |
|--- |--- |--- |
| [!UICONTROL Email Sender] | Exibição da loja | Determina o contato da loja que aparece como o remetente da mensagem enviada quando uma lista de desejos é compartilhada. Contato padrão: `General Contact` |
| [!UICONTROL Email Template] | Exibição da loja | Determina o modelo de email usado para a mensagem enviada quando uma lista de desejos é compartilhada. Modelo padrão: `Share Wishlist` |
| [!UICONTROL Max Emails Allowed to be Sent] | Exibição da loja | Determina o número máximo de emails que podem ser enviados em um lote. Definir um limite máximo pode ajudar a reduzir a carga no servidor. O número máximo permitido é 10.000. Valor padrão: `10` |
| [!UICONTROL Email Text Length Limit] | Exibição da loja | Determina o número máximo de caracteres que podem ser incluídos na mensagem. O número máximo permitido é 10.000. Valor padrão: `255` |

{style="table-layout:auto"}

## [!UICONTROL My Wish List Link]

![Link da Minha Lista de Desejos](./assets/wishlist-my-wishlist-link.png)<!-- zoom -->

<!--[My Wish List Link](https://experienceleague.adobe.com/pt-br/docs/commerce-admin/stores-sales/shopper-tools/wish-lists/wishlist-configuration) -->

| Campo | [Escopo](../../getting-started/websites-stores-views.md#scope-settings) | Descrição |
|--- |--- |--- |
| [!UICONTROL Display Wish List Summary] | Site | Configura a exibição do Resumo da lista de desejos no painel da conta do cliente. Opções: `Display number of items in wish list` / `Display item quantities` |

{style="table-layout:auto"}
