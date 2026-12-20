---
title: Verificação de segurança
description: Saiba como executar uma verificação de segurança aprimorada e monitorar cada um dos sites do Adobe Commerce e do Magento Open Source.
exl-id: 87d4739f-496c-4e47-89a3-70d3969c0fdb
role: Admin
feature: Security, Site Management, Reporting
TQID: 'https://experienceleague.adobe.com/htuqRHD-ZLrN42IPAdZrEzbea8UirA0xS9eMcksZNQs'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: 938d2364-5176-55ec-80f1-9415253e5e51
    internal-label: Site Management
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: eddd9b14-83bd-4ff4-9072-54a4a484abb7
    internal-label: Administration
source-git-commit: 99c63c81b0c8211bb765e4da970f71fc31df7713
workflow-type: tm+mt
source-wordcount: '1263'
ht-degree: 0%
---
# Verificação de segurança

Monitore seus sites da Adobe Commerce e da Magento Open Source em busca de riscos de segurança e malware e receba atualizações e notificações de segurança.

- Obtenha o insight no status de segurança em tempo real de sua loja.
- Receba sugestões com base nas práticas recomendadas para ajudar a resolver problemas.
- Programar uma verificação de segurança para execução semanal, diária ou sob demanda.
- Executar mais de 21.000 testes de segurança para ajudar a identificar malware em potencial.
- Acesse relatórios históricos de segurança que rastreiam e monitoram o progresso de seus sites.
- Acesse o relatório de varredura que mostra verificações bem-sucedidas e falhas, com qualquer ação recomendada.

A Ferramenta de verificação de segurança está disponível gratuitamente no painel da sua [conta Commerce/Magento](../getting-started/commerce-account-create.md). Para obter informações técnicas, consulte [Configurar a Ferramenta de Verificação de Segurança](https://experienceleague.adobe.com/pt-br/docs/commerce-on-cloud/user-guide/launch/overview#set-up-the-security-scan-tool) no _Guia de Infraestrutura do Commerce na Nuvem_.

![Ferramenta de Verificação de Segurança](./assets/magento-security-scan.png){width="600" zoomable="yes"}

## Fluxo de trabalho (WRK)

Para configurar a Ferramenta de verificação de segurança no seu site do Adobe Commerce ou Magento Open Source, execute duas etapas:

1. [Configurar o site para verificação de segurança](#step-1-set-up-your-site-for-security-scanning)
2. [Configurar verificações de segurança automáticas](#step-2-configure-automatic-security-scans)

### Etapa 1: configurar o site para verificação de segurança

1. Na página inicial da Commerce, entre na sua [conta Commerce/Magento](../getting-started/commerce-account-create.md).

2. Revise e aceite os termos para usar a Ferramenta de verificação de segurança.

   1. No painel esquerdo, escolha **[!UICONTROL Security Scan]**.
   1. Clique em **[!UICONTROL Go to Security Scan]**.
   1. Leia o **[!UICONTROL Terms and Conditions]**.
   1. Clique em **[!UICONTROL Agree]** para continuar.

3. Na página _[!UICONTROL Monitored Websites]_, clique em **[!UICONTROL +Add Site]**.

   Se você tiver vários sites com domínios diferentes, configure uma verificação separada para cada domínio.

   ![Sites Monitorados](./assets/monitored-website.png){width="600" zoomable="yes"}

4. Verifique sua propriedade do domínio do site gerando e adicionando um código de confirmação à ferramenta de verificação de segurança.

   O processo para adicionar o código de confirmação varia dependendo do tipo de vitrine eletrônica que você está usando. Siga as etapas para o tipo de vitrine eletrônica.

>[!BEGINTABS]

>[!TAB vitrine da Commerce]

1. Insira o **[!UICONTROL Site URL]** e **[!UICONTROL Site Name]**.
1. Clique em **[!UICONTROL Generate Confirmation Code]**.
1. Clique em **Copiar** para copiar seu código de confirmação para a área de transferência.

   ![Gerar Código de Confirmação](./assets/scan-site1.png){width="400" zoomable="yes"}

1. Faça logon no Admin da loja como um usuário com privilégios totais de administrador e faça o seguinte:

   1. Na barra lateral _Admin_, vá para **[!UICONTROL Content]** > _[!UICONTROL Design]_>**[!UICONTROL Configuration]**.
   1. Localize seu site na lista e clique em **[!UICONTROL Edit]**.
   1. Expandir ![Seletor de expansão](../assets/icon-display-expand.png) a seção **[!UICONTROL HTML Head]**.
   1. Role para baixo até **[!UICONTROL Scripts and Style Sheets]** e clique na caixa de texto ao final de qualquer código existente. Cole o código de confirmação na caixa de texto.

      ![Scripts e Folhas de Estilo](./assets/scan-paste-code.png){width="600" zoomable="yes"}

   1. Quando terminar, clique em **[!UICONTROL Save Configuration]**.

1. Retorne à página _[!UICONTROL Security Scan]_&#x200B;na sua conta do Commerce e clique em **[!UICONTROL Verify Confirmation Code]**&#x200B;para estabelecer a propriedade do domínio.

>[!TAB vitrine da PWA]

1. Insira o **[!UICONTROL Site URL]** e **[!UICONTROL Site Name]**.

1. Para **[!UICONTROL Confirmation Code]**, escolha a opção `META Tag` e clique em **[!UICONTROL Generate Code]**.

1. Clique em **[!UICONTROL Copy]** para copiar a Marca META do código de confirmação gerado para a área de transferência.

   ![Gerar Código de Confirmação](./assets/scan-site2.png){width="400" zoomable="yes"}

1. Vá para o diretório do projeto da loja PWA Studio e faça o seguinte:

   1. No diretório do projeto PWA Studio, vá para `packages > venia-concept > template.html`.
   1. Adicione o código de confirmação copiado (a tag do META gerada) ao cabeçalho do HTML e salve as alterações.

      ![Copiar Código de Confirmação](./assets/code-pwa.png){width="600" zoomable="yes"}

   1. Volte para a CLI do PWA Studio e use o fio para instalar dependências de projeto e executar o comando build de projeto.

      ```sh
      yarn install &&
      yarn build
      ```

   1. *No seu projeto na nuvem*, crie uma pasta `pwa` e copie o conteúdo dentro da pasta `dist` do projeto da vitrine.

      ```sh
      mkdir pwa && cp -r <path to your storefront project>/dist/* pwa
      ```

   1. Use a ferramenta Git CLI para preparar, confirmar e enviar essas alterações para o projeto na nuvem.

      ```sh
      git add . &&
      git commit -m "Added storefront file bundles" &&
      git push origin
      ```

      Depois que o processo de criação for concluído, as alterações serão implantadas na loja da PWA.

1. Retorne à página _[!UICONTROL Security Scan]_&#x200B;na sua conta do Commerce e clique em **[!UICONTROL Verify Confirmation Code]**&#x200B;para estabelecer a propriedade do domínio.

>[!TAB AEM Storefront]

1. Insira o **[!UICONTROL Site URL]** e **[!UICONTROL Site Name]**.

1. Para **[!UICONTROL Confirmation Code]**, escolha a opção `HTML Content` ou `META Tag` e clique em **[!UICONTROL Generate Code]**.

1. Clique em **[!UICONTROL Copy]** para copiar o código de confirmação gerado para a área de transferência.

   ![Gerar Código de Confirmação](./assets/scan-site3.png){width="400" zoomable="yes"}

1. Vá para o diretório do projeto da loja AEM e faça o seguinte:

   1. No diretório do projeto da loja do AEM, vá para `head.html`.
   1. Adicione o código de confirmação copiado (o Conteúdo do HTML gerado ou a Marca do META) ao arquivo `head.html` e salve as alterações.

   >[!NOTE]
   >
   >A verificação da propriedade do site funciona somente se a confirmação for adicionada diretamente ao arquivo `head.html` no diretório do projeto da vitrine AEM. Ele não pode ser adicionado por meio de ferramentas de edição de página da Web, como a Criação de documentos ou o Editor universal.

   ![Copiar Código de Confirmação](./assets/code-aem.png){width="600" zoomable="yes"}

1. Use a ferramenta Git CLI para preparar, confirmar e enviar essas alterações para o repositório do projeto.

   ```sh
   git add . &&
   git commit -m "Added security scan confirmation code" &&
   git push origin
   ```

   Depois que o processo de criação for concluído, as alterações serão implantadas na loja da AEM.

1. Retorne à página _[!UICONTROL Security Scan]_&#x200B;na sua conta do Commerce e clique em **[!UICONTROL Verify Confirmation Code]**&#x200B;para estabelecer a propriedade do domínio.

>[!ENDTABS]

### Etapa 2: configurar verificações de segurança automáticas

1. Após verificar com êxito a propriedade do site, configure as opções **[!UICONTROL Set Automatic Security Scan]** para um dos seguintes tipos:

   **Verificar Semanalmente (recomendado)**:

   Escolha os **[!UICONTROL Week Day]**, **[!UICONTROL Time]** e **[!UICONTROL Time Zone]** nos quais a verificação deve ocorrer todas as semanas.

   Por padrão, a verificação é programada para começar toda semana à meia-noite de sábado, UTC, e continuar até a madrugada de domingo.

   ![Verificar Semanalmente](./assets/scan-weekly.png){width="500" zoomable="yes"}

   **Verificar Diariamente**:

   Escolha as **[!UICONTROL Time]** e **[!UICONTROL Time Zone]** em que a verificação deve ocorrer todos os dias.

   Por padrão, a verificação é agendada para começar todos os dias à meia-noite, UTC.

   ![Verificação Diária](./assets/scan-daily.png){width="500" zoomable="yes"}

1. Digite o **[!UICONTROL Email Address]** onde deseja receber notificações de verificações concluídas e atualizações de segurança.

>
>
>Somente a conta que configurou a verificação de um site pode exibir seus relatórios no [painel Verificação de Segurança](https://account.magento.com/scanner/websites/grid/). Outros usuários podem configurar suas próprias verificações para exibir relatórios online. Para compartilhar relatórios de verificação por email, especifique os recipients no campo **[!UICONTROL Receive report notifications and security updates at]** ao configurar a verificação automática.

    ![Endereço de email](./assets/scan-notification-email.png){width=&quot;400&quot; zoomable=&quot;yes&quot;}

1. Quando terminar, clique em **[!UICONTROL Submit]**.

   Após verificar a propriedade do domínio, o site é exibido na lista Sites monitorados da sua conta da Commerce.

1. Se você tiver vários sites com domínios diferentes, repita esse processo para configurar uma verificação de segurança para cada um.

## Gerenciar falhas de verificação

A Ferramenta de verificação de segurança permite gerenciar falhas de verificação diretamente na exibição de relatório. Você pode marcar falhas específicas de verificação como falsos positivos e excluí-las da sua pontuação de risco.

### Benefícios do gerenciamento de falhas de verificação

O gerenciamento de falhas de verificação ajuda você a manter uma visão geral de segurança mais precisa do armazenamento:

- Redução de falsos positivos nos relatórios de segurança.
- Concentrando-se em questões de segurança relevantes que precisam de atenção.
- Mantendo uma visão mais clara do verdadeiro status de segurança da sua loja.
- Eliminação da necessidade de entrar em contato com o suporte para falsos positivos conhecidos.
- Economizando tempo com falhas de varredura autogerenciável que você já tenha investigado.

Cenários comuns nos quais você pode querer marcar uma falha de verificação como falso positivo incluem:

- Quando você já tiver aplicado uma correção de segurança que a ferramenta de varredura não detectou.
- Quando um problema detectado não é aplicável à configuração de armazenamento específica.
- Quando tiver implementado uma medida de segurança alternativa que resolva a preocupação.
- Quando a falha da verificação se baseia em uma configuração definida intencionalmente para as necessidades da sua empresa.

### Ignorar falhas de verificação

Para gerenciar as falhas de varredura identificadas como falsos positivos, siga estas etapas:

1. Na página _[!UICONTROL Monitored Websites]_, clique em **[!UICONTROL View Report]**&#x200B;para o site que você deseja gerenciar.

1. Na exibição de relatório, localize a verificação com falha que deseja marcar como falso positivo.

1. Clique em **[!UICONTROL Ignore]** para a falha da verificação específica.

   ![Ignorar falhas de verificação](assets/security-scan-ignore-failure.png){width="600" zoomable="yes"}

1. Clique em **[!UICONTROL Apply Changes]** para salvar sua seleção.

A falha de verificação ignorada é movida para a seção _[!UICONTROL Ignored Results]_&#x200B;e é excluída da sua pontuação de risco.

### Parar de ignorar falhas de verificação

Se precisar restaurar uma falha de varredura ignorada anteriormente para o monitoramento ativo, siga estas etapas:

1. Na exibição de relatório, role até a seção _[!UICONTROL Ignored Results]_.

1. Clique em **[!UICONTROL Stop Ignoring]** para a falha de verificação que você deseja restaurar.

   ![Não ignorar falhas de verificação](assets/security-scan-stop-ignoring-failure.png){width="600" zoomable="yes"}

1. Clique em **[!UICONTROL Apply Changes]** para salvar sua seleção.

A falha na verificação retorna à seção _[!UICONTROL Failed Scans]_&#x200B;e é incluída na sua pontuação de risco.

### Exibir falhas de verificação ignoradas

Os resultados ignorados são exibidos em uma seção separada do relatório e a pontuação de risco é atualizada automaticamente para refletir somente as falhas de verificação ativas. Você pode gerenciar várias falhas de varredura de uma só vez, selecionando vários itens antes de aplicar as alterações.

![Exibir falhas de verificação ignoradas](assets/security-scan-view-ignored-failures.png){width="600" zoomable="yes"}
