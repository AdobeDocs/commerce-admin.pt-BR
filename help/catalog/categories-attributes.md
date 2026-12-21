---
title: Atributos de categoria
description: Crie e gerencie atributos de categoria no catálogo.
autotag-review: '2026-12-14T23:47:34.083Z'
TQID: 'https://experienceleague.adobe.com/TtBd7BGUk32u-6FIu-09zmtrYPjTV8Ow0wQIVCjYWyw'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: ad53064dbb044b80ef61937b7507fda1f9ab0573
workflow-type: tm+mt
source-wordcount: '302'
ht-degree: 0%
---

# Atributos de categoria

>[!NOTE]
>
>Este recurso está disponível para o **Adobe Commerce na nuvem ou no local** integrado ao Adobe Commerce Optimizer por meio do [[!DNL Adobe Commerce Optimizer Connector]](https://experienceleague.adobe.com/pt-br/docs/commerce/aco-optimizer-connector/overview).

Atributos de categoria são campos adicionais usados para descrever categorias no catálogo. Por exemplo, é possível adicionar campos para um subtítulo de categoria ou resumo. A configuração de armazenamento define quais atributos estão disponíveis quando você configura uma categoria.

Você pode definir um atributo de categoria como um dos seguintes tipos:

* `Text Field` — Um campo de linha única para inserção de texto, como um subtítulo.
* `Text Area` — Um campo de várias linhas para inserção de texto mais longo, como um resumo.
* `Yes/No` — Uma seleção com `Yes` e `No` valores predefinidos
* `Date` — Um campo para selecionar ou inserir uma data, indicando quando um evento ocorre.

## Gerenciar atributos de categoria

A página _[!UICONTROL Category Attributes]_&#x200B;mostra os atributos que estão disponíveis para categorias.

![Grade de atributos de categoria](./assets/category-attributes-grid.png){width="600" zoomable="yes"}

A grade contém as seguintes informações:

| Coluna | Descrição |
|--- |--- |
| [!UICONTROL ID] | O identificador exclusivo atribuído ao atributo. |
| [!UICONTROL Attribute Code] | O nome interno usado para identificar o atributo. |
| [!UICONTROL Default Label] | O rótulo que identifica o atributo. |
| [!UICONTROL Data Type] | O tipo de informação que o atributo contém. |

{style="table-layout:auto"}

Use os [controles de filtro](../getting-started/admin-grid-controls.md) para localizar um atributo de categoria na grade. Use o menu **[!UICONTROL Select]** na coluna _[!UICONTROL Action]_&#x200B;para gerenciar um atributo.

## Criar um atributo de categoria

1. Na barra lateral _Admin_, vá para **[!UICONTROL Stores]** > [!UICONTROL Attributes] > **[!UICONTROL Category]**.

1. No canto superior direito, clique em **[!UICONTROL Add New Attribute]**.

   ![Propriedades de atributo de categoria](./assets/category-attribute-properties.png){width="600" zoomable="yes"}

1. Para **[!UICONTROL Default Label]**, insira um rótulo que identifique o atributo.

1. Digite um **[!UICONTROL Attribute Code]** exclusivo.

   O código do atributo deve usar letras minúsculas e números, com sublinhados permitidos. O código deve começar com uma letra e não pode conter espaços.

1. Defina **[!UICONTROL Data Type]** para o tipo de informação que o atributo contém.

   | Tipo de dados | Descrição |
   |--- |--- |
   | [!UICONTROL Text Field] | Um campo de linha única para inserção de texto. |
   | [!UICONTROL Text Area] | Um campo de várias linhas para inserir texto mais longo. |
   | [!UICONTROL Yes/No] | Uma seleção com `Yes` e `No` valores predefinidos. |
   | [!UICONTROL Date] | Um campo para selecionar ou inserir uma data. |

   {style="table-layout:auto"}

1. Clique em **[!UICONTROL Save]**.
