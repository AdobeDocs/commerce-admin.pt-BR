---
title: Criar e acessar sua conta do Commerce
description: Saiba como criar uma conta do [!DNL Commerce], entrar com uma Adobe ID, vincular a ID do MAGE, redefinir a senha e compartilhar o acesso à conta com usuários confiáveis.
badgePaas: label="Somente PaaS" type="Informative" url="https://experienceleague.adobe.com/pt-br/docs/commerce/user-guides/product-solutions" tooltip="Aplica-se somente a projetos do Adobe Commerce na nuvem (infraestrutura do PaaS gerenciada pela Adobe) e a projetos locais."
exl-id: 45f938c8-9bd9-4bd3-ac12-cce722a61e03
feature: User Account
TQID: 'https://experienceleague.adobe.com/yLnMGRFDtzHhx0bEg5QhKJWc2cr-psvuq9RMEhbHX0s'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: 4560f5f5-d00c-5b5d-b61b-369d85ef7a26
    internal-label: User Account
subfeature_v2:
  - id: d41d3a54-9721-475c-abd6-295bebfba9e4
    internal-label: Login credentials and URLs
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
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 72e6f71abd46b4e89323275783659c03e9d69c49
workflow-type: tm+mt
source-wordcount: '1931'
ht-degree: 0%
---
# Crie e acesse sua conta do [!DNL Commerce]

para projetos do Adobe Commerce implantados na infraestrutura em nuvem ou no local, uma conta do [!DNL Commerce] é o seu ponto de acesso central para gerenciar serviços da Adobe Commerce. No painel de conta, você pode exibir assinaturas, gerenciar chaves de API de Serviços do [!DNL Commerce], revisar informações de cobrança do histórico e colaborar com outros usuários em sua organização.

Dois identificadores são envolvidos quando você acessa uma conta do [!DNL Commerce]:

- Adobe ID: o logon que você usa para entrar em sua conta do [!DNL Commerce].
- ID DA MAGEM: O identificador da sua conta do [!DNL Commerce] e seus direitos. Ele é gerado quando a conta é criada e vinculada à sua Adobe ID.

Este tópico ajuda a:

- Crie uma conta [!DNL Commerce], entre e redefina sua senha.
- Entender [cenários de Adobe ID e MAGE ID](#adobe-id-and-mage-id-scenarios) em situações comuns.
- Veja como a [propriedade da conta e as licenças](#account-ownership-and-licenses) afetam seus direitos de acesso e suporte, incluindo como encontrar a organização [!DNL Commerce].
- Compartilhe o acesso à sua conta.

Para [enviar seu primeiro caso de suporte](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) ou gerenciar sua relação com o Adobe Commerce fora de uma vitrine específica, comece criando ou acessando sua conta do [!DNL Commerce].

Acesse sua conta do [!DNL Commerce] na [[!DNL Commerce] página de logon da conta](https://account.magento.com/customer/account/login). As informações e os serviços disponíveis para você dependem da propriedade da conta, das permissões e dos direitos de sua organização.

Por exemplo, somente o [Proprietário da Licença](#account-ownership-and-licenses) pode gerar as [!DNL Commerce] chaves da API de Serviços necessárias para conectar os Serviços do [!DNL Commerce] aos seus espaços de dados SaaS. Por padrão, cada projeto inclui um espaço de dados de produção e dois de teste. Os usuários compartilhados não podem gerar chaves em nome do Proprietário da licença. O Proprietário da licença pode compartilhar chaves com a equipe de desenvolvimento, conforme necessário.

A captura de tela a seguir mostra o painel da conta.

![Sua conta [!DNL Commerce]](./assets/home-acct.png){width="700"}

>[!NOTE]
>
>A conta [!DNL Commerce] não fornece mais acesso aos registros de cobrança atuais. A seção [!UICONTROL Billing History] exibe somente faturas mais antigas que foram criadas antes de a Adobe mover o faturamento para um sistema separado. Para faturas emitidas após dezembro de 2024, entre em contato com o Gerente de sucesso do cliente (CSM). Estas faturas não estão disponíveis na página de conta [!DNL Commerce].

O logon da conta [!DNL Commerce] é separado do logon de Administrador da loja. Normalmente, você usa credenciais diferentes para cada sistema, e o acesso a cada sistema é gerenciado de forma independente. Para usar sua Adobe ID para entrar no Administrador da loja também, consulte [Configurar a [!DNL Commerce] Integração do Administrador com o Adobe ID](/help/getting-started/adobe-ims-config.md) no *Guia de Integração do IMS para[!DNL Commerce]*.

## Criar uma conta [!DNL Commerce] {#create-a-commerce-account}

Qualquer pessoa pode criar uma conta gratuita do [!DNL Commerce]. O endereço de email que você usa só pode ser associado a uma conta [!DNL Commerce].

>[!NOTE]
>
>Use uma Adobe ID para criar e acessar uma conta do [!DNL Commerce].
>
>Se você for um novo Proprietário da licença ou um proprietário de conta existente que não entrou desde agosto de 2022, deverá criar ou fazer logon com uma Adobe ID usando o mesmo endereço de email que a ID do MAGE. Antes de conceder o [Acesso Compartilhado](#providing-shared-access-to-your-commerce-account) ou gerar as chaves da API de Serviços do [!DNL Commerce], você deve vincular o Adobe ID à sua ID do MAGE. Consulte [Entrar na sua [!DNL Commerce] conta](#sign-in-to-your-commerce-account).

1. Vá para a [[!DNL Commerce] página de logon da conta](https://account.magento.com/customer/account/login/).

1. Clique em **[!UICONTROL Sign in with Adobe ID]**.

1. Se você não tiver uma Adobe ID, clique em **[!UICONTROL Create an account]**. Caso contrário, pule para a última etapa.

   ![Criar um link de conta](./assets/account-create-link.png){width="700"}

1. Preencha o formulário de inscrição.

   ![Informações da conta](./assets/account-create.png){width="700"}

1. Clique em **[!UICONTROL Create account]**.

1. Insira o código de verificação enviado para seu endereço de email.

   ![Inserir código de verificação](./assets/verification-code.png){width="700"}

1. Depois de criar e verificar sua Adobe ID, volte para a [[!DNL Commerce] página de logon da conta](https://account.magento.com/customer/account/login).

   Uma ID de IMAGEM é gerada e vinculada automaticamente à sua Adobe ID.

>[!NOTE]
>
>Após criar sua conta, a Adobe recomenda que você configure a verificação de [duas etapas para a sua Adobe ID](https://helpx.adobe.com/br/account/individual/sign-in-and-security/security-and-recovery/set-up-two-step-verification.html).

## Entrar na sua conta [!DNL Commerce] {#sign-in-to-your-commerce-account}

Uma Adobe ID é necessária para acessar sua conta do [!DNL Commerce]. Você deve vincular um Adobe ID usando o mesmo endereço de email que sua MAGEID se estiver em um dos seguintes grupos:
- **Novos Proprietários de Licença**: sua licença do Commerce foi provisionada recentemente com uma MAGEID e você ainda não a vinculou a uma Adobe ID.
- **Titulares da conta herdada**: você tem uma conta MAGEID mais antiga e não entrou desde agosto de 2022.

1. Vá para a [[!DNL Commerce] página de logon da conta](https://account.magento.com/customer/account/login/).

1. Clique em **[!UICONTROL Sign in with Adobe ID]**.

   ![Entrar com a tela de logon do Adobe](./assets/sign-in-with-adobe.png){width="700"}

1. Digite seu endereço de email e clique em **[!UICONTROL Continue]**.

1. Para concluir o logon, siga os prompts.

   O painel da sua conta [!DNL Commerce] é aberto.

## Redefinir sua senha

Redefina a senha do seu Adobe ID.

1. Vá para a [[!DNL Commerce] página de logon da conta](https://account.magento.com/customer/account/login/).

1. Clique em **[!UICONTROL Sign in with Adobe ID]**.

1. Clique em **[!UICONTROL Get help signing in]**.

   ![Obter ajuda para entrar](./assets/sign-in-get-help.png){width="700"}

1. Clique em **[!UICONTROL Reset your password]**.

   ![Alterar sua senha](./assets/change-password.png){width="700"}

1. Insira seu endereço de email.

1. Clique em **[!UICONTROL Continue]**.

   Para concluir a redefinição, siga os prompts.

## Cenários do Adobe ID e da MAGE ID {#adobe-id-and-mage-id-scenarios}

Uma conta clássica do [!DNL Commerce], também chamada de conta da Magento, é a conta que contém a ID da MAGE e seus direitos. Você o gerencia na [[!DNL Commerce] página de logon da conta](https://account.magento.com/customer/account/login) e entra com uma Adobe ID vinculada à ID da MAGE. Ela é separada do acesso ao projeto na nuvem.

A tabela a seguir mostra o que fazer com sua Adobe ID e MAGE ID em cada situação e o que esperar posteriormente.

| Cenário | O que está acontecendo | O que fazer com o Adobe ID | O que fazer para a ID MAGE / conta [!DNL Commerce] | Resultado |
| --- | --- | --- | --- | --- |
| Novo no Adobe e [!DNL Commerce] | Sem Adobe ID, sem ID MAGE | Crie uma Adobe ID quando solicitado durante o logon na [[!DNL Commerce] página de logon da conta](https://account.magento.com/customer/account/login). | Depois que a Adobe ID for criada, faça logon novamente. | Uma conta do [!DNL Commerce] é criada e uma ID de IMAGEM é gerada e vinculada à Adobe ID |
| Tem Adobe ID, mas nenhuma ID de IMAGEM ainda | Usa apenas outros produtos da Adobe ou nunca entrou na página de logon da conta [!DNL Commerce]. | Entre na [conta do Adobe Commerce](https://account.magento.com/customer/account/login) com uma Adobe ID. | A primeira entrada bem-sucedida cria a conta [!DNL Commerce] e a ID MAGE | A ID da MAGE é criada e vinculada automaticamente |
| Cliente [!DNL Commerce] herdado com ID MAGE antiga | Tem uma ID de MAGE histórica, mas nenhuma Adobe ID | Crie uma Adobe ID em <https://account.adobe.com> usando o mesmo email que a ID de IMAGEM existente | Entrar na [[!DNL Commerce] página de logon da conta](https://account.magento.com/customer/account/login) usando **[!UICONTROL Sign in with Adobe ID]** | A ID da MAGE existente está vinculada à nova Adobe ID |
| Transferência de conta para um novo proprietário ou endereço de email | O caminho correto depende de o proprietário atual e o novo proprietário já terem Adobe IDs e MAGE IDs | Identifique o tipo de transferência em [Transferir uma conta do Adobe Commerce](commerce-account-transfer.md). Alguns caminhos de transferência usam um endereço de email temporário. | Após a conclusão das alterações no email do Adobe ID, o novo proprietário envia uma solicitação de suporte para que o Suporte possa atualizar os registros da conta. | O novo proprietário tem a conta [!DNL Commerce]. A propriedade do projeto na nuvem não é alterada. |
| Usa somente o logon de projeto na nuvem (accounts.magento.cloud) | Pode acessar o projeto na nuvem, mas não a conta clássica [!DNL Commerce]. | Continuar usando o Adobe ID para o projeto na nuvem | Se as licenças/o Marketplace forem necessários, entre também na [[!DNL Commerce] página de logon da conta](https://account.magento.com/customer/account/login) com a mesma Adobe ID. | Uma conta [!DNL Commerce] clássica e uma ID de IMAGEM são criadas e vinculadas à Adobe ID. O acesso ao projeto na nuvem permanece separado. Para conectar os logons de contas do magento.cloud e do Magento.com, consulte [Link Magento.com e logons de contas do accounts.magento.cloud](https://experienceleague.adobe.com/pt-br/docs/commerce-knowledge-base/kb/faq/linking-magento-com-and-accounts-magento-cloud-account-logins). |
| Novo proprietário da licença com uma MAGEID recém-provisionada | Uma nova licença do [!DNL Commerce] e a MAGEID foram criadas para o seu endereço de email, mas você ainda não entrou ou vinculou uma Adobe ID. | Entre na [página de logon da conta da Commerce](https://account.magento.com) usando **[!UICONTROL Sign in with Adobe ID]**. | Insira o endereço de email que corresponde ao da licença ou crie uma nova Adobe ID em account.adobe.com usando esse mesmo endereço de email. | Sua Adobe ID está vinculada à MAGEID recém-provisionada, desbloqueando os direitos de conta do [!DNL Commerce] e permitindo que você conceda Acesso Compartilhado. |

Se você espera direitos de [!DNL Commerce], mas não vê uma ID de IMAGEM, entre na [[!DNL Commerce] conta](https://account.magento.com/customer/account/login) com a Adobe ID que usa o endereço de email associado a esses direitos. Se a ID da MAGE ou os direitos ainda não forem exibidos, entre em contato com o Suporte ou com o proprietário da conta.

## Propriedade da conta e licenças {#account-ownership-and-licenses}

A propriedade da conta e a licença do [!DNL Commerce] determinam o que você pode fazer com a conta e se os direitos de suporte estão disponíveis.

O proprietário da conta, também conhecido como Proprietário da licença, gerencia a conta clássica do Commerce e as responsabilidades comerciais associadas à licença. O proprietário da conta pode conceder Acesso Compartilhado.

Uma organização do [!DNL Commerce] é a entidade no Suporte da Adobe Experience League à qual a conta do [!DNL Commerce] e os direitos de suporte estão associados. Select a organização quando você enviar ou gerenciar casos de suporte do [!DNL Commerce].

- Se você não for o proprietário da conta, [crie sua [!DNL Commerce] conta](#create-a-commerce-account) primeiro e peça ao proprietário da conta para conceder a você o [Acesso Compartilhado](#providing-shared-access-to-your-commerce-account), que dá a você acesso limitado à conta.
- Se o proprietário da conta não tiver feito logon desde agosto de 2022, ele deverá criar uma Adobe ID com o mesmo endereço de email que sua ID de IMAGEM. Antes de conceder o Acesso compartilhado, é necessário vincular o Adobe ID à ID da IMAGEM. Consulte [Entrar na sua [!DNL Commerce] conta](#sign-in-to-your-commerce-account).
- Se o proprietário da conta tiver deixado a empresa, não tiver mais acesso à conta ou se você precisar transferir a conta para um endereço de email diferente, use o [processo de transferência de conta](commerce-account-transfer.md) para mover a propriedade para um novo contato ou endereço de email.
- Se você não conseguir encontrar sua organização [!DNL Commerce] ao enviar um [caso de suporte](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case), verifique o seguinte:
  - Confirme se você selecionou a organização correta.
  - Confirme se sua conta tem o direito de suporte necessário.
  - Se ambos estiverem corretos, entre em contato com o Suporte ou com o proprietário da conta para investigar a associação entre sua conta e a organização.
- Se a licença tiver expirado, os direitos de suporte não estarão disponíveis até que a licença seja renovada.
- Se a licença for rereservada em um novo contrato ou transferida para uma organização diferente, o novo Proprietário da licença deverá vincular seu Adobe ID à ID da MAGE associada à nova licença e conceder o Acesso compartilhado novamente. O Acesso compartilhado da ID de IMAGEM anterior não é transferido automaticamente.

  Se a rereserva também tiver criado uma nova organização [!DNL Commerce], os usuários deverão enviar casos de suporte na nova organização, pois a organização anterior não aceita mais novos casos.

## Compartilhar acesso à sua conta [!DNL Commerce] {#providing-shared-access-to-your-commerce-account}

Os proprietários de contas podem conceder acesso compartilhado a funcionários e provedores de serviços confiáveis para trabalhar com suporte e funções relacionadas à conta, incluindo abrir e rastrear casos de suporte. O Acesso Compartilhado fornece acesso limitado à sua conta do [!DNL Commerce]. Ele não transfere a propriedade nem concede acesso ao projeto do Cloud Console.

- Se você não for o proprietário da conta, [crie sua [!DNL Commerce] conta](#create-a-commerce-account) antes de solicitar que o proprietário da conta conceda Acesso Compartilhado.

- Se o proprietário da conta tiver deixado a empresa ou não tiver mais acesso à conta, use o [processo de transferência de conta](commerce-account-transfer.md) para mover a propriedade para um novo contato. O proprietário da conta configura o Acesso compartilhado. O suporte do não a configura.

>[!NOTE]
>
>Os usuários compartilhados não podem conceder ou transferir o Acesso compartilhado a outros usuários.

Para ver as etapas detalhadas, consulte [Compartilhar uma [!DNL Commerce] conta](/help/getting-started/commerce-account-share.md).

>[!MORELIKETHIS]
>
>- [Compartilhar uma [!DNL Commerce] conta](commerce-account-share.md) — Conceder acesso limitado a usuários confiáveis
>- [Transferir uma conta do Adobe Commerce](commerce-account-transfer.md)—Mover a propriedade para um novo contato ou endereço de email
>- [Proteger sua [!DNL Commerce] conta](commerce-account-secure.md)—Habilitar autenticação de dois fatores
>- [Guia do Usuário de Suporte da Experience League para Adobe Commerce](https://experienceleague.adobe.com/pt-br/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide)—Envie e gerencie casos de suporte
