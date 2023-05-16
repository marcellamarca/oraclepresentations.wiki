### AUTONOMOUS DATABASE SAFE ### 


LAP 1 (PREPARE SEU AMBIENTE)

_Tarefa 1: Habilite o Oracle Data Safe em uma região do seu Tenancy_


Habilite o Oracle Data Safe em uma região de sua locação. Se o Oracle Data Safe já estiver habilitado na região desejada de sua locação ou se você estiver trabalhando em um ambiente fornecido pela Oracle, você poderá ignorar essa tarefa.


1.  Na barra de ferramentas do Oracle Cloud Infrastructure à direita, selecione a região da locação na qual você deseja habilitar o Oracle Data Safe. Normalmente, você deixa sua região de origem selecionada, por exemplo, Leste dos EUA (Ashburn).

2.  No menu de navegação, selecione Banco de Dados Oracle e, em seguida, Data Safe. A página Visão geral é exibida.


3.  Clique em Ativar Segurança de Dados e aguarde alguns minutos para que o serviço seja habilitado. Quando ele está habilitado, uma mensagem de confirmação é exibida no canto superior direito.



_Tarefa 2: Criar um compartimento_



Crie um compartimento para si mesmo no Oracle Cloud Infrastructure Identity and Access Management (IAM). A partir daqui, nos referimos a esse compartimento como "seu compartimento". Se você tiver um compartimento existente em sua locação que possa usar, poderá ignorar essa tarefa.

1.  No menu de navegação, selecione Identidade e Segurança e, em seguida, Compartimentos. A página Compartimentos no IAM é exibida.

2.  Clique em Criar compartimento. A caixa de diálogo Criar compartimento é exibida.

3.  Digite um nome para o seu compartimento: AutonomousRace

4.  Insira uma descrição para o compartimento.

5.  Selecione um compartimento pai.

6.  Clique em Criar compartimento.



_Tarefa 3: Provisionar um banco de dados Autonomous - ATP_



Crie um banco de dados ATP (Processamento Autônomo de Transações) em seu compartimento. Antes de prosseguir, certifique-se de que você tenha cota suficiente em sua locação para criar um Banco de Dados Autônomo (Sempre Livre).

Nota: Se você planeja usar um banco de dados ATP existente em sua locação ou está usando um ambiente fornecido pela Oracle, você pode ignorar essa tarefa.


1.  No menu de navegação, selecione Banco de Dados Oracle e, em seguida, Processamento Autônomo de Transações.

2.  Na seção Filtros à esquerda, verifique se o tipo de carga de trabalho é Processamento de Transações ou Tudo para que você possa exibir a listagem do banco de dados depois de criá-lo.

3.  Na lista suspensa Compartimento, selecione seu compartimento.  _AutonomousRace_

4.  Clique em Criar Banco de Dados Autônomo.

5.  Na página Criar Banco de Dados Autônomo, forneça informações básicas para seu banco de dados:

`     • Compartimento - _AutonomousRace_`

     `• Nome para exibição - Insira um nome memorável para o banco de dados para fins de exibição.`

     `• _Nome do banco de dados - [Insira um nome de banco de dados. É importante usar apenas letras e números, começando com uma letra. O comprimento máximo é de 14 caracteres. Não há suporte para sublinhados_.]`

     `• Tipo de carga de trabalho - Selecione Processamento de transações.`
  
     `• Tipo de implantação - Deixe a opção Infraestrutura compartilhada selecionada.  `

     `• Sempre Livre - Selecione esta opção movendo o controle deslizante para a direita.`

     `• Versão do banco de dados - _Deixe 19c selecionado_.`
 
     `• Contagem de OCPU - _Você obtém 1 OCPU_.`
  
     `• Armazenamento - _Você obtém 0,02 TB de armazenamento._  `

     `• Senha e Confirmar Senha -  `

`Especifique uma senha para o usuário do   banco de dados ADMIN e anote-a. A senha deve ter entre 12 e 30 caracteres e incluir pelo menos uma letra maiúscula, uma letra minúscula e um caractere numérico. Ele não pode conter seu nome de usuário ou o caractere de aspas duplas (").`


  ` • OCPU Autoscaling: _Desmarque_`

   `• Storage Autoscaling: _Desmarque_`

   `• Tipo de acesso - _Deixe o acesso seguro de qualquer lugar selecionado_`

   `• Tipo de Licença - _Deixar Licença incluída selecionada_.`


6.  Clique em Criar Banco de Dados Autônomo. A página Detalhes do Banco de Dados Autônomo é exibida.

7.  Aguarde alguns minutos para que sua instância de banco de dados seja provisionada. A página de detalhes do Banco de Dados Autônomo é exibida. 


Aguarde até que AVAILABLE seja exibido abaixo do ícone ATP grande.



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/c69aef41-0710-43c0-872e-2687d66da219)


_Tarefa 4: Menu Ações do Oracle Database_


As Ações de Banco de Dados fornecem uma maneira de executar comandos SQL no banco de dados de destino. As instruções passo a passo para acessar as Ações do Banco de Dados são abordadas aqui. Os laboratórios simplesmente dizem para "acessar a planilha SQL em Ações de Banco de Dados". Você sempre pode consultar essas etapas para obter ajuda, se necessário.


1.  Na parte superior da página de detalhes do Banco de Dados Autônomo, clique em Ações do Banco de Dados. Uma nova guia do navegador é aberta chamada Oracle Database Actions with Database Actions | Barra inicial exibida na parte superior da página.

    ` • Se esta página não for exibida, verifique se as janelas pop-up são permitidas no navegador.`

     `• Mantenha esta aba aberta durante todo o workshop. Se a sessão expirar, você sempre poderá entrar novamente.`

2.  Se você for solicitado a entrar no banco de dados de destino, entre como o usuário ADMIN.

   `  • Se um administrador de locação forneceu um Banco de Dados Autônomo, obtenha a senha do administrador de locação.`

     `• Se você estiver usando um ambiente fornecido pela Oracle, digite a senha ADMIN que lhe foi fornecida.`

3.  Na seção Desenvolvimento, clique em SQL.

4.  Feche as caixas de diálogo de aviso e ajuda.

5.  Revise a interface. Aqui estão as maneiras de usar as Ações de Banco de Dados durante o workshop:

`     • No painel Navegador à esquerda, selecione tabelas do esquema HCM1 no banco de dados de destino.`

     `• Na planilha à direita, você executa comandos e scripts SQL.`

     `• Nas guias Resultado da Consulta e Saída do Script na parte inferior da página, você revisa os resultados da consulta e a saída gerada a partir da execução de scripts. `




![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/1e554cdc-d947-4d33-8384-b2cbd7ee18d8)



_Tarefa 5: Carregar dados de exemplo no banco de dados_


Como usuário ADMIN no banco de dados, execute o script SQL load-data-safe-sample-data_admin.sql para carregar dados de exemplo no banco de dados  . Esse script cria várias tabelas com dados de exemplo que você pode usar 


para praticar com os recursos do Oracle Data Safe. Ele também gera atividade de banco de dados para o usuário  ADMIN.

1.  Baixe o script [load-data-safe-sample-data_admin.sql](https://objectstorage.us-ashburn-1.oraclecloud.com/p/AUKfPIGuTde04z4OnuaZN2EP0LxNl4hJWI2jZiTw23aWzSoa2_Byvs8OGPw20-dt/n/c4u04/b/livelabsfiles/o/security-library/load-data-safe-sample-data_admin.sql) e abra-o em um editor de texto, como o Bloco de Notas.


2.  Copie o script inteiro para a área de transferência e cole-o na planilha em Ações do Banco de Dados. A última linha do script é a seguinte:
selecione null como "End of script" de dual;

3.  Na barra de ferramentas, clique no botão Executar script  e aguarde até que o script termine de ser executado. Não se preocupe se vir algumas mensagens de erro no  separador Saída de Script. Eles são esperados na primeira vez que você executar o script.

`     • O script leva alguns minutos para ser executado.`
     `•	No canto inferior esquerdo, a roda dentada pode permanecer parada por cerca de um minuto e, em seguida, gira à medida que o script é processado. A saída do script é exibida após a conclusão da execução do script.`
     `• O script termina com a mensagem END OF SCRIPT.`


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/dd9e6323-dbc0-401f-8ed1-3516d58b6bbd)


4.  Para garantir que os dados de exemplo sejam carregados com êxito, no final da saída do script, examine a contagem de linhas para cada tabela no esquema HCM1.  As contagens devem ser as seguintes:

`     • PAÍSES - 25 linhas`
     `• DEPARTAMENTOS - 27 linhas`
     `• FUNCIONÁRIOS - 107 fileiras`
     `• EMP_EXTENDED - 107 linhas`
     `• JOBS - 19 linhas`
     `• JOB_HISTORY - 10 linhas`
     `• LOCAIS - 23 linhas`
     `• REGIÕES - 4 linhas`
     `• SUPPLEMENTAL_DATA - 149 linhas`

Se os resultados forem diferentes dos especificados acima, execute novamente o  script [load-data-safe-sample-data_admin.sql]

(https://objectstorage.us-ashburn-1.oraclecloud.com/p/VEKec7t0mGwBkJX92Jn0nMptuXIlEpJ5XJA-A6C9PymRgY2LhKbjWqHeB5rVBbaV/n/c4u04/b/livelabsfiles/o/data-management-library-files/load-data-safe-sample-data_admin.sql).


5.  Ações de Atualizar Banco de Dados: atualize a página do navegador e verifique se o esquema HCM1 está listado na primeira lista suspensa no  painel Navegador.


6.  Deixe o SQL | A guia Ações do Banco de Dados Oracle é aberta porque você retorna a ela ao longo deste workshop.  Retornar ao banco de dados autônomo | Guia Oracle Cloud Infrastructure.




_LAP 2 (CADASTRE SEU BANCO DE DADOS)_



Registrar um banco de dados autônomo com o Oracle Data Safe

Introdução

Para usar um banco de dados com o Oracle Data Safe, primeiro você precisa registrá-lo no Oracle Data Safe. Um banco de dados registrado é chamado de banco de dados de destino no Oracle Data Safe.
Comece explorando as opções para registrar bancos de dados de destino e, em seguida, registre seu banco de dados usando o assistente. Em seguida, navegue até Oracle Data Safe e visualize a lista de bancos de dados de destino registrados para confirmar se o seu está listado. Explore a Central de Segurança, que é o hub central do Oracle Data Safe, onde você pode acessar a Avaliação de Segurança, a Avaliação do Usuário, a Descoberta de Dados, o Mascaramento de Dados, a Auditoria de Atividades, os Alertas e o painel do Oracle Data Safe.


_Tempo estimado de laboratório: 10 minutos_


Objectivos

Neste laboratório, você irá:

`     • Explore  as opções de  registro do banco de dados de destino`

     `• Registre seu banco de dados com o Oracle Data Safe usando o assistente`

     `• Acesse o Oracle Data Safe e visualize sua lista de bancos de dados de destino registrados`

     `• Explore a Central de Segurança`

Pré-requisitos

Este laboratório pressupõe que você tenha:

     • Obteve uma conta Oracle Cloud 

     • [Prepare seu ambiente](https://oracle-livelabs.github.io/security/data-safe/workshops/paid/index.html?lab=prepare-environment&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598) para este workshop (consulte Prepare seu ambiente)


Suposições

     • Seus valores de dados provavelmente são diferentes daqueles mostrados nas capturas de tela.

     • Por favor, ignore as datas para os dados. As capturas de tela são feitas em vários momentos e podem diferir entre laboratórios e dentro de laboratórios.
Recolher todas as tarefas



_T_arefa 1: Explorar as opções de registro do banco de dados de destino._ _



Você tem três opções para registrar um Banco de Dados Autônomo em Infraestrutura Compartilhada com acesso seguro de qualquer lugar:

   `  • Use o link Registrar na  página Detalhes do Banco de Dados Autônomo (método de um clique sem interação).`

     `• Use o assistente Bancos de Dados Autônomos na página Visão geral do serviço Oracle Data Safe (método guiado com opções de personalização).`

     `• Registre manualmente seu banco de dados de destino na página Destinos Registrados (método avançado sem orientação).`


1.  Retornar ao banco de dados autônomo |  Guia do navegador Oracle Cloud Infrastructure. Você parou pela última vez na  página de detalhes do Banco de Dados Autônomo.
Se você navegou para fora desta página: No menu de navegação, selecione Banco de Dados Oracle e, em seguida, Processamento Autônomo de Transações. Selecione o compartimento (se necessário) e clique no nome do banco de dados.


2.  Role a página para baixo e, em Segurança de dados, observe que há uma  opção Registrar. Por favor, não clique no link e, em vez disso, vamos ver as outras opções.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/05a09fd0-99f3-4503-b9c7-8316e120a179)


3.  No menu de navegação, selecione Banco de Dados Oracle e, em seguida, Data Safe. A  página Visão geral é exibida. Nesta página, há assistentes para registrar os seguintes tipos de bancos de dados. Para um Banco de Dados Autônomo em Infraestrutura Compartilhada com acesso seguro de qualquer lugar, use o assistente de Bancos de Dados Autônomos.

`     • Bancos de Dados Autônomos`

     `• Bancos de dados Oracle Cloud`

     `• Bancos de dados locais  Oracle`

     `• Bancos de dados Oracle  em computação`

     `• Bancos de dados Oracle Cloud@Customer`


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/96cc4296-819e-4400-85d9-5f689cdde47a)


4.  Em Data Safe à esquerda, selecione Bancos de Dados de Destino.

5.  À direita, clique em Registrar Banco de Dados. A partir daqui, você pode configurar os detalhes de registro. Esse método pressupõe que você já tenha concluído os pré-requisitos.



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/6a25a787-0300-40a8-ab12-4a09760622d2)



6.  Clique em Cancelar.

_Tarefa 2: Registrar seu banco de dados com o Oracle Data Safe usando o assistente_


Para registrar um banco de dados diferente de um banco de dados ATP para este workshop, siga as instruções de registro específicas para seu tipo de banco de dados no guia Administrando o Oracle Data Safe. Consulte a  seção Saiba mais na parte inferior desta página.

1.  Clique em Registrar banco de dados via assistente. A página Visão geral é exibida.

2.  No bloco Bancos de Dados Autônomos, clique em Iniciar Assistente. A primeira página do assistente chamada Selecionar Banco de Dados é exibida.

3.  Na primeira lista suspensa, selecione seu banco de dados. Se necessário, clique em Alterar compartimento, selecione seu compartimento e selecione seu banco de dados.

4.  (Opcional) Altere o nome de exibição padrão do banco de dados de destino. Esse nome é exibido nos relatórios do Oracle Data Safe.

5.  (Opcional) Selecione um compartimento diferente no qual salvar o banco de dados de destino. Normalmente, você seleciona o compartimento no qual o banco de dados reside.

6.  (Opcional) Insira uma descrição para o banco de dados de destino.

7.  Observe a mensagem na parte inferior da página: O banco de dados selecionado está configurado para ser acessível com segurança de qualquer lugar. As etapas 2 ('Opção de conectividade) e 3 ('Adicionar regra de segurança') não são necessárias e serão ignoradas.  Se o banco de dados tiver um endereço IP privado, você precisará configurar um ponto de extremidade privado e regras de segurança do Oracle Data Safe.



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/e1779f45-e145-4675-aff2-c2d89159d4ed)



8.  Clique em Avançar.

9.  Na página Revisar e Enviar, revise as informações. Para fazer uma alteração, você pode retornar à  página Selecionar Banco de Dados.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/761d4de0-c0a5-4d33-b5d9-f529084fc412)


10.  Clique em Registrar. A página Progresso do Registro é exibida  brevemente e, em seguida, a página Detalhes do Banco de Dados de Destino é exibida.


11.  Aguarde até que o status do banco de dados de destino se transforme em ACTIVE, o que significa que o banco de dados de destino está totalmente registrado. Em seguida, revise as informações e opções fornecidas na página.

     `• Você pode exibir/editar o nome e a descrição do banco de dados de destino.`

     `• Você pode exibir o Oracle Cloud Identifier (OCID), quando o banco de dados de destino foi registrado, o nome do compartimento para onde o banco de dados de destino foi registrado, o tipo de banco de dados (Banco de Dados Autônomo) e o protocolo de conexão (TLS). As informações variam dependendo  do tipo de  banco de dados de destino.`

     `• Você tem opções para editar os detalhes da conexão (alterar o protocolo de conexão), mover o registro do banco de dados de destino para outro compartimento, cancelar o registro do banco de dados de destino e adicionar tags.`


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/deb2d4f4-492b-41b4-b810-5f2c7a4f02ee)


_Tarefa 3: Acessar o Oracle Data Safe e exibir sua lista de bancos de dados de destino registrados_


1.  Na trilha na parte superior da página, clique em Bancos de Dados de Destino.

2.  Em Escopo da Lista, verifique se o compartimento está selecionado e desmarque Incluir compartimentos filho.  Seu banco de dados de destino registrado está listado à  direita.

     • Um banco de dados de destino com um status ACTIVE significa que ele está atualmente registrado no Oracle Data Safe.

     • Um banco de dados de destino com um status DELETED significa que ele não está mais registrado no Oracle Data Safe. A listagem é removida 45 dias após o cancelamento do registro do banco de dados de destino.



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/ca9bd62b-8e79-4d3c-9c4a-6c5256d36b09)


_Tarefa 4: Explorar a Central de Segurança_


1.  Na trilha na parte superior da página, clique em Data Safe. A página Visão geral é exibida.

2.  Em Central de Segurança à esquerda, clique em Painel e revise o painel. Role para baixo para ver todos os gráficos. Verifique se o compartimento está selecionado em Escopo da lista. Opcionalmente, você pode desmarcar Incluir compartimentos filho para que os dados no painel reflitam apenas os bancos de dados de destino em seu compartimento.

`     • Na Central de Segurança, você pode acessar todos os recursos do Oracle Data Safe, incluindo o painel, a Avaliação de Segurança, a Avaliação do Usuário, a Descoberta de Dados, o Mascaramento de Dados, a Auditoria de Atividades e os Alertas.`

     `• Quando você registra um banco de dados de destino, o Oracle Data Safe cria automaticamente uma avaliação de segurança e uma avaliação do usuário para você. É por isso que os gráficos Avaliação de Segurança, Avaliação do Usuário, Uso de Recursos e Resumo de Operações no painel já têm dados.`

     `• Durante o registro, o Oracle Data Safe também detecta trilhas de auditoria no banco de dados de destino. É por isso que o gráfico Trilhas de auditoria  no painel mostra uma trilha de auditoria com o status Em transição para seu banco de dados autônomo. Posteriormente, você inicia essa trilha de auditoria para coletar dados de auditoria no Oracle Data Safe.`


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/1b501ac8-9f95-408d-b7ac-564c5fc3a7fc)



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/10718fa8-ed5b-4afd-9106-e7c6fbacd942)



### FINAL LAP 3 (TESTE SUAS HABILIDADES COM AUDIT)### 


_Auditar a atividade do banco de dados_

Introdução

No Oracle Data Safe, você pode provisionar políticas de auditoria em seus bancos de dados de destino e coletar dados de auditoria no repositório do Oracle Data Safe. Há políticas de auditoria básicas, de administrador, de usuário, pré-definidas e personalizadas da Oracle, bem como políticas de auditoria projetadas para ajudar sua organização a atender aos padrões de conformidade. Quando você registra um banco de dados de destino, o Oracle Data Safe cria automaticamente um perfil de auditoria, uma política de auditoria e trilhas de auditoria relevantes para o banco de dados de destino.


Comece revisando as configurações globais no Oracle Data Safe. Em seguida, revise o perfil de auditoria, a(s) faixa(s) de auditoria e a política de auditoria que são criadas automaticamente para o banco de dados de destino. Inicie a coleta de dados de auditoria no banco de dados de destino e provisione algumas políticas de auditoria. Analise os eventos de auditoria, exiba relatórios, crie um relatório de auditoria personalizado e baixe o relatório de auditoria personalizado como um PDF.


_Tempo estimado de laboratório: 20 minutos_


Objetivos

Neste laboratório, você irá:

`     • Revise as configurações globais do Oracle Data Safe`

     `• Revisar o perfil de auditoria do banco de dados de destino`

     `• Revise a política de auditoria do banco de dados de destino`

     `• Revise a(s) pista(s) de auditoria do banco de dados de destino`

     `• Exibir a quantidade de registros de auditoria disponíveis no banco de dados de destino para a(s) pista(s) de auditoria descoberta(s)`

     `• Iniciar coleta de dados  de auditoria`

     `• Revise o  painel Auditoria de atividades`

     `• Provisionar políticas de auditoria no banco de dados de destino`

     `• Analisar os eventos de auditoria do banco de dados de destino`

     `• Exibir o relatório Todas as  atividades`

     `• Criar um  relatório de auditoria personalizado`

     `• Gerar e baixar um relatório de auditoria personalizado como PDF`

     `• Exibir o histórico do relatório de auditoria `

     `• Agende seu relatório de auditoria personalizado`


T_arefa 1: Revisar as configurações globais do Oracle Data Safe_

1.  Acesse a página Visão geral do Oracle Data Safe  clicando em Data Safe na  trilha na parte superior da página.

2.  Em Data Safe, clique em Configurações.

3.  Revise as configurações globais.

`     • Cada serviço regional do Oracle Data Safe em uma locação tem configurações globais para uso pago, período de retenção on-line e período de retenção de arquivamento.`

     `• As configurações globais são aplicadas a todos os bancos de dados de destino, a menos que seus perfis de auditoria os substituam.`

     `• Por padrão, o uso pago é habilitado para todos os bancos de dados de destino, o período de retenção online é definido como o valor máximo de 12 meses e o período de retenção de arquivamento é definido como o valor mínimo de 0 meses. Observe que você não pode habilitar o uso pago para uma conta de avaliação gratuita.`



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/f85a368b-ec39-41f2-bb1d-e2ec5bfa20ae)



_Tarefa 2: Revisar o perfil de auditoria do banco de dados de destino_


1.  Na trilha de navegação, clique em Data Safe.

2.  Em Central de Segurança à esquerda, clique em Auditoria de Atividade.

3.  Em Recursos Relacionados, clique em Perfis de Auditoria.

4.  Na  lista suspensa Compartimento, em Escopo da Lista, verifique se o compartimento está selecionado.

5.  À direita, revise as informações do perfil de auditoria sobre o banco de dados de destino e clique no nome do banco de dados de destino para exibir mais detalhes.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/605b01ef-162b-4b28-a008-bfb158f28cd3)


6.  Revise os detalhes no perfil de auditoria.

 `    • Há configurações padrão para uso pago, período de retenção online e período de retenção offline.`

     `• Todas as configurações iniciais do perfil de auditoria do banco de dados de destino são herdadas das configurações globais do Oracle Data Safe, mas você pode modificá-las aqui conforme necessário.`


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/881db2db-5b70-41ad-889a-ab7e825ae694)


_Tarefa 3: Revisar a(s) pista(s) de auditoria do banco de dados de destino_


1.  Na trilha na parte superior da página, clique em Auditoria de Atividades.

2.  À esquerda, em Recursos Relacionados, clique em Trilhas de Auditoria.

3.  Em Escopo da Lista à esquerda, verifique se o compartimento está selecionado.

4.  Em Filtros à esquerda, selecione o banco de dados de destino.

5.  À direita, revise a(s) pista(s) de auditoria do banco de dados de destino. O Oracle Data Safe detecta uma trilha de auditoria para um banco de dados autônomo chamado UNIFIED_AUDIT_TRAIL.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/1662fcc9-6cda-47a4-b0b5-67f3d90272fc)


6.  Clique no nome do banco de dados de destino para uma das trilhas de auditoria e revise as informações na página Detalhes da Trilha de Auditoria. É aqui que você pode gerenciar a coleta de dados de auditoria para a trilha de auditoria. Observe que a trilha de  auditoria está inativa no momento.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/38713820-5b2d-4c20-aace-f7f730a86bf6)


6.  Clique no nome do banco de dados de destino para exibir mais detalhes na página Detalhes da Política de Auditoria. Role para baixo e revise a lista de políticas de auditoria disponíveis para o banco de dados de destino.

  `   • Um círculo cinza significa que a política de auditoria ainda não está provisionada no banco de dados de destino. Um  círculo verde significa que a política de auditoria é provisionada.`

     `• Você pode optar por provisionar e habilitar qualquer número de políticas de auditoria no banco de dados de destino e definir filtros em usuários e funções.`



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/e54bdda7-f787-4747-a47c-ae276a78a70b)



_Tarefa 5: Exibir a quantidade de registros de auditoria disponíveis no banco de dados de destino para a(s) pista(s) de auditoria descoberta(s)_


1.  Na trilha na parte superior da página, clique em Auditoria de Atividades.

2.  À esquerda, em Recursos Relacionados, clique em Perfis de Auditoria.

3.  Na  lista suspensa Compartimento à esquerda, verifique se o compartimento está selecionado.
 
4.  Na lista suspensa Bancos de Dados de Destino à esquerda, selecione o banco de dados de destino.

5.  À direita, clique no nome do banco de dados de destino.

6.  Role para baixo até a seção Volume de Auditoria de Computação e clique em Disponível no Banco de Dados de Destino. A caixa de diálogo Computar Volume Disponível é exibida.

7.  Para a data de início, clique no widget de calendário e selecione a data atual às 00:00 UTC. Selecione a data atual porque o banco de dados de destino é novo.

8.  Na lista suspensa Locais da trilha, selecione UNIFIED_AUDIT_TRAIL.

9.  Clique em Computar e aguarde até que o Oracle Data Safe calcule o volume de auditoria disponível.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/7434c98a-dcfd-4490-8f72-525d127bb36f)



10.  Na coluna Disponível no Banco de Dados de Destino, exiba o número de registros de auditoria do UNIFIED_AUDIT_TRAIL.

`     • No nosso caso, o número de registros no UNIFIED_AUDIT_TRAIL é pequeno porque o banco de dados de destino acabou de ser provisionado. Para um banco de dados de destino mais antigo, no entanto, provavelmente há um grande número de registros de auditoria.`

     `• O Oracle Data Safe divide os números por mês. Esses valores ajudam você a decidir sobre uma data de início para a trilha de auditoria do Oracle Data Safe.`

     `• Não se preocupe se o número de registros de auditoria em seu sistema for diferente do mostrado abaixo.`


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/61e33c26-7044-45a8-a46d-58bfce6248a6)


_Tarefa 6: Iniciar a coleta de dados  de auditoria_



1.  Na trilha na parte superior da página, clique em Auditoria de Atividades.

2.  À esquerda, em Recursos Relacionados, clique em Trilhas de Auditoria.

3.  Na  lista suspensa Compartimento à esquerda, verifique se o compartimento está selecionado.
 
4.  Na lista suspensa Bancos de Dados de Destino à esquerda, selecione o banco de dados de destino.

5.  À direita, clique no nome do banco de dados de destino do UNIFIED_AUDIT_TRAIL. A página Detalhes da Trilha de Auditoria é exibida.

6.  Clique em Iniciar. Uma caixa de diálogo Iniciar Trilha de Auditoria: UNIFIED_AUDIT_TRAIL é exibida.

7.  Configure uma data de início com base nos dados na região Volume de Auditoria de Computação do perfil de auditoria exibido na tarefa 5 (etapa 10). Por exemplo, se você tiver um mês listado (fevereiro de 2023), poderá definir a data de início para o início de janeiro.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/fff4abd8-a6e2-41d3-a68a-2631fbb7010e)

8.  Clique em Iniciar. Aguarde até que o Estado da Coleção mude de STARTING para COLLECTING e, em seguida, para IDLE.   Demora  cerca de um minuto.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/17fc35ca-5bd9-4f4f-bd14-28661fff52d9)



_Tarefa 7: Revisar o painel Auditoria de atividades_


1.  Na trilha na parte superior da página, clique em Auditoria de Atividades.Por padrão, o painel Auditoria de Atividades mostra um resumo dos eventos de auditoria da última semana para todos os bancos de dados de destino na forma de gráficos e tabelas. À esquerda, em Listar Escopo  e Filtros, você pode filtrar por compartimento, período de tempo e banco de dados de destino.

2.  Na  lista suspensa Compartimentos à esquerda, verifique se o compartimento está selecionado. 

3.  Na lista suspensa Bancos de Dados de Destino à esquerda, selecione o banco de dados de destino. O painel é atualizado automaticamente para incluir estatísticas de eventos de auditoria apenas para o banco de dados de destino.

4.  Revise os gráficos.

`     • O gráfico Atividade de Login com Falha mostra o número de logons com falha no banco de dados de destino na última semana. Você pode ou não ter nenhum logon com falha, dependendo de como você interagiu em Ações de Banco de Dados até agora.`

     `• O gráfico Atividade do administrador mostra o número de alterações de esquema de banco de dados  , logons, alterações de configuração de auditoria e alterações de direitos no banco de dados de destino na última semana.`

     `• O gráfico Todas as atividades mostra a contagem total de eventos de auditoria no banco de dados de destino para o período de tempo especificado`


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/78d0a5b6-fbe9-4385-9ad6-2b7e33faf5ba)



5.  Na guia Resumo de Eventos, revise as estatísticas das categorias de eventos de auditoria.
As estatísticas incluem o número de bancos de dados de destino que têm um evento de auditoria em cada categoria de evento e o número total de eventos por categoria. Como você está exibindo estatísticas somente para o banco de dados de destino, a coluna Bancos de Dados de Destino mostra essas estatísticas.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/52d09334-1a0f-4325-9540-6f6459bb3fe2)


6.  Clique na guia Resumo de Destino e revise as várias contagens de eventos de auditoria por banco de dados de destino.
Os eventos de auditoria incluem o número de falhas de login, alterações de esquema, alterações de direitos, alterações de configurações de auditoria, todas as atividades (todos os eventos de auditoria), violações do Cofre de Banco de Dados e alterações de política do Cofre de Banco de Dados.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/520ed015-3d8b-46e7-bc01-42d83bdf5523)


_Tarefa 8: Provisionar políticas de auditoria_


1.  Em Recursos Relacionados, clique em Políticas de Auditoria.

2.  Na  lista suspensa Compartimento à esquerda, verifique se o compartimento está selecionado. 

3.  Na lista suspensa Bancos de Dados de Destino à esquerda, selecione o banco de dados de destino.

4.  À direita, clique no nome do banco de dados de destino.

5.	Observe que as seguintes diretivas de auditoria personalizadas são provisionadas no banco de dados de destino, mas ainda não estão habilitadas:

`     • APP_USER_NOT_APP_SERVER`

     `• ADB_OPERATOR_AUDIT`

     `• EMPSEARCH_SELECT_USAGE_BY_PETE`

     `• EMP_RECORD_CHANGES`

6.  Clique em Atualizar e provisionar. O painel Provisionar políticas de auditoria é exibido.

7.  Selecione Excluir atividade do usuário do Data Safe.

8.  Em Auditoria Básica, selecione  Alterações de Esquema de Banco de Dados  e Atividade Crítica de Banco de Dados.

9.  Em Auditoria de Atividades Administrativas, selecione Atividade do Usuário Administrador.

10.  Em Políticas Personalizadas, selecione APP_USER_NOT_APP_SERVER.

11.  Clique em Atualizar e Provisionar para provisionar as políticas selecionadas no banco de dados de destino.



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/175b2fa4-80d0-4d18-a5f2-86d06da8b3df)



12.  Aguarde a conclusão do provisionamento e exiba as informações de política atualizadas na página. Observe que as políticas habilitadas agora têm círculos verdes.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/cc0da957-98d8-4a2e-aa09-527e308fe46f)


_Tarefa 9: Analisar os eventos de auditoria do banco de dados de destino_


1.  Na trilha na parte superior da página, clique em Auditoria de Atividades.

2.  Na lista suspensa Bancos de Dados de Destino à esquerda, selecione o banco de dados de destino.

O painel é atualizado automaticamente para incluir estatísticas de eventos de auditoria para o banco de dados de destino.  Percebe  alguma diferença nos  números?


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/c1f864c4-bca0-43d7-9e44-aef85e605a86)


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/36b9c6ae-1111-4a94-afa5-f7db4830d8a3)



3.  Você percebe que há alterações de esquema. Para investigar, na guia Resumo de Eventos, clique em Alterações de esquema por administrador para ver mais detalhes.

4.  Na página Alterações de esquema por administrador, examine o seguinte:

  `   • Os filtros definidos na parte superior da página. Há dois filtros definidos em Tempo de Operação, definindo o período de tempo da última semana. `
`Há um filtro definido na ID de destino, definindo o banco de dados de destino para seu banco de dados.`

     `• O número total de destinos, usuários de banco de dados, hosts de cliente, instruções CREATE,  instruções ALTER e instruções DROP `

     `• O número total  de eventos`

     `• Os  eventos de auditoria individuais `


5.  Clique na seta para baixo no final de qualquer linha na tabela de eventos para ver mais detalhes sobre o evento. Quando você clica na seta para baixo, ela muda para uma seta para cima.



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/2934e38a-2271-483d-b245-6f54d0a67450)



6.  O que foi emitido pelo SQL?

Resposta: Role para baixo até o item de linha Texto SQL. Aqui você pode optar por mostrar o SQL ou copiá-lo. O SQL emitido foi o seguinte:



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/f882b7b3-1d0c-426d-a362-f6b1a2f8024b)



_Tarefa 10: Exibir o relatório Todas as atividades_


Por padrão, o relatório Todas as atividades mostra eventos de auditoria da última semana para todos os bancos de dados de destino no(s) compartimento(s) selecionado(s).


1.  Em Recursos Relacionados, clique em Relatórios de Auditoria. O Oracle Data Safe possui os seguintes relatórios de auditoria predefinidos:

  `   • Todas as atividades`

     `• Atividade Administrativa`

     `• Alterações de usuário/direitos`

     `• Alterações na política de auditoria`

     `• Atividade de Login`

     `• Acesso aos dados`

     `• Modificação de dados`

     `• Alterações no esquema do banco de dados`

     `• Atividade segura de dados`

     `• Atividade do Database Vault`


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/62494a19-5d75-44ba-90f3-20b8bc0d5a1f)



2. Certifique-se de que o compartimento está selecionado. Desmarque Incluir compartimentos filho.

3.Clique no relatório Todas as atividades para exibi-lo.

4.	Exiba os filtros definidos no relatório

     • Por padrão, o relatório é filtrado para mostrar eventos de auditoria da última semana para todos os bancos de dados de destino no(s) compartimento(s) selecionado(s).
     • Você pode criar filtros adicionais conforme necessário.

5.	Veja os totais no relatório.

`     • Você pode clicar em Destinos, Usuários de Banco de Dados e Hosts de Cliente para exibir a lista de destinos, usuários de banco de dados e hosts de cliente, respectivamente.   `
     `• Se você clicar em DMLs, Alterações de privilégio, DDLs, Alterações de usuário/direito, Falhas de login, Êxitos de logon ou  Total de eventos     , a tabela de eventos de auditoria será filtrada adequadamente. `

6.	Role para baixo e exiba os eventos de auditoria individuais.

7.	Para exibir mais detalhes de um evento de auditoria específico, clique na seta para baixo para expandir a linha e mostrar detalhes do evento específico. Para obter alguns detalhes, você pode copiar seus valores para a área de transferência.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/7929fb4b-3b04-4267-a266-7d13bcd12d62)



_Tarefa 11: Criar um relatório de auditoria personalizado_



1.	Na parte superior do relatório Todas as atividades, adicione os dois filtros a seguir. Para adicionar um filtro, clique em + Outro Filtro. Quando terminar de definir os parâmetros de filtro, clique em Aplicar.

 `    • Destino = seu-nome-do-banco de dados de destino`

     `• Proprietário do objeto  = HCM1`


2.	Clique em Gerenciar colunas. No  painel Gerenciar colunas,  selecione as colunas Destino, Usuário do banco de dados, Evento, Objeto, Tempo de operação e Políticas de auditoria unificadas.   Clique em Aplicar alterações.

A tabela exibe as colunas selecionadas. Observe também que os totais também são ajustados.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/a777c6c5-e8cc-40b2-a4f4-09838dd9d1e0)


3. Clique em Criar Relatório Personalizado. A caixa de diálogo Criar Relatório Personalizado é exibida.

4. Digite o nome de exibição All Activity Report no esquema: HCM1 no destino your-target-database-name. Insira uma descrição opcional. Selecione seu compartimento, se necessário. Clique em Criar Relatório Personalizado e aguarde até que o relatório seja gerado.



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/60bff7de-f0e5-4f48-8d60-953c0e8363b9)



5. Na  caixa de diálogo Criar Relatório Personalizado, clique no link clique aqui para navegar até o relatório personalizado.

`• Se você precisar modificar seu relatório personalizado, clique em Salvar Relatório para salvar as alterações.`

`• Para exibir seu relatório personalizado no futuro, em Recursos Relacionados para Auditoria de Atividades, clique em Relatórios de Auditoria. `


Clique na  guia Relatórios Personalizados e clique no nome do relatório de auditoria personalizado.


_Tarefa 12: Gerar e baixar um relatório de auditoria personalizado como PDF_


1.	Na página do relatório de auditoria personalizado, clique em Gerar Relatório. A caixa de diálogo Gerar Relatório é exibida.

2.	Deixe o PDF selecionado.

3.	Digite o nome de exibição All Activity Report no esquema: HCM1 no destino your-target-database-name.

4.	(Opcional)  Insira uma descrição.

5.	Certifique-se de que o compartimento está selecionado.

6.	Deixe a hora de início do relatório como está.

7.	Clique em Gerar relatório  e aguarde até que o relatório PDF seja gerado. Uma mensagem é exibida informando que a geração do relatório está concluída.



![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/4b72195a-0c1e-4cda-970a-7c2e81d250ae)



8.	Clique no link aqui para baixar o relatório.

9.	Se você for solicitado a abrir ou salvar o relatório, escolha salvar.

10.	Feche a  caixa de diálogo Gerar Relatório.

11.	Abra o relatório PDF e visualize-o.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/770dde27-8f8c-45e1-b057-5dac9dd4b7c9)


12.	Para fechar o relatório PDF, feche a guia do navegador.



_Tarefa 13: Terminar a Corrida (Enviar E-mail com o Relatório)_


Oficial de Corrida: [marcelo.m.santos@oracle.com](mailto:marcelo.m.santos@oracle.com)

Subject: {EMPRESA} Corrida Autônoma

Arquivo ou arquivos anexados :

DFReport.pdf (Relatório gerado pelo DataSafe)
DManagement.pdf (Tela Datamanagement Enablement Evidence)
DMCapacityManagement.pdf (tela de evidência com  o painel de  gerenciamento de capacidade)

Você está pronto..................!!!!!!!!!!!!!






























