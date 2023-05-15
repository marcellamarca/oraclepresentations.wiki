AUTONOMOUS DATABASE SAFE ( 3 VOLTAS)


LAP 1 (PREPARE SEU AMBIENTE)

Tarefa 1: Habilite o Oracle Data Safe em uma região do seu Tenancy


Habilite o Oracle Data Safe em uma região de sua locação. Se o Oracle Data Safe já estiver habilitado na região desejada de sua locação ou se você estiver trabalhando em um ambiente fornecido pela Oracle, você poderá ignorar essa tarefa.



1.	Na barra de ferramentas do Oracle Cloud Infrastructure à direita, selecione a região da locação na qual você deseja habilitar o Oracle Data Safe. Normalmente, você deixa sua região de origem selecionada, por exemplo, Leste dos EUA (Ashburn).

2.	No menu de navegação, selecione Banco de Dados Oracle e, em seguida, Data Safe. A página Visão geral é exibida.


3.	Clique em Ativar Segurança de Dados e aguarde alguns minutos para que o serviço seja habilitado. Quando ele está habilitado, uma mensagem de confirmação é exibida no canto superior direito.

Tarefa 2: Criar um compartimento


Crie um compartimento para si mesmo no Oracle Cloud Infrastructure Identity and Access Management (IAM). A partir daqui, nos referimos a esse compartimento como "seu compartimento". Se você tiver um compartimento existente em sua locação que possa usar, poderá ignorar essa tarefa.

1.	No menu de navegação, selecione Identidade e Segurança e, em seguida, Compartimentos. A página Compartimentos no IAM é exibida.

2.	Clique em Criar compartimento. A caixa de diálogo Criar compartimento é exibida.

3.	Digite um nome para o seu compartimento: AutonomousRace

4.	Insira uma descrição para o compartimento.

5.	Selecione um compartimento pai.

6.	Clique em Criar compartimento.


Tarefa 3: Provisionar um banco de dados Autonomous - ATP

Crie um banco de dados ATP (Processamento Autônomo de Transações) em seu compartimento. Antes de prosseguir, certifique-se de que você tenha cota suficiente em sua locação para criar um Banco de Dados Autônomo (Sempre Livre).
Nota: Se você planeja usar um banco de dados ATP existente em sua locação ou está usando um ambiente fornecido pela Oracle, você pode ignorar essa tarefa.


1.	No menu de navegação, selecione Banco de Dados Oracle e, em seguida, Processamento Autônomo de Transações.

2.	Na seção Filtros à esquerda, verifique se o tipo de carga de trabalho é Processamento de Transações ou Tudo para que você possa exibir a listagem do banco de dados depois de criá-lo.

3.	Na lista suspensa Compartimento, selecione seu compartimento.  AutonomousRace

4.	Clique em Criar Banco de Dados Autônomo.

5.	Na página Criar Banco de Dados Autônomo, forneça informações básicas para seu banco de dados:

o	Compartimento - Autonomo usRace
o	Nome para exibição - Insira um nome memorável para o banco de dados para fins de exibição.
o	Nome do banco de dados - Insira um nome de banco de dados. É importante usar apenas letras e números, começando com uma letra. O comprimento máximo é de 14 caracteres. Não há suporte para sublinhados.
o	Tipo de carga de trabalho - Selecione Processamento de transações.  **
o	Tipo de implantação - Deixe a opção Infraestrutura compartilhada selecionada.  **
o	Sempre Livre - Selecione esta opção movendo o controle deslizante para a direita.  **
o	Versão do banco de dados - Deixe 19c selecionado.  **
o	Contagem de OCPU - Você obtém 1 OCPU.  **
o	Armazenamento - Você obtém 0,02 TB de armazenamento.  **
o	Senha e Confirmar Senha -  Especifique uma senha para o usuário do   banco de dados ADMIN e anote-a. A senha deve ter entre 12 e 30 caracteres e incluir pelo menos uma letra maiúscula, uma letra minúscula e um caractere numérico. Ele não pode conter seu nome de usuário ou o caractere de aspas duplas (").
o	OCPU Autoscaling: Desmarque
o	Storage Autoscaling: Desmarque
o	Tipo de acesso - Deixe o acesso seguro de qualquer lugar selecionado.  **
o	Tipo de Licença - Deixar Licença incluída selecionada.
6.	Clique em Criar Banco de Dados Autônomo. A página Detalhes do Banco de Dados Autônomo é exibida.
7.	Aguarde alguns minutos para que sua instância de banco de dados seja provisionada. A página de detalhes do Banco de Dados Autônomo é exibida. Aguarde até que AVAILABLE seja exibido abaixo do ícone ATP grande.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/c69aef41-0710-43c0-872e-2687d66da219)


Tarefa 4: Menu Ações do Oracle Database

As Ações de Banco de Dados fornecem uma maneira de executar comandos SQL no banco de dados de destino. As instruções passo a passo para acessar as Ações do Banco de Dados são abordadas aqui. Os laboratórios simplesmente dizem para "acessar a planilha SQL em Ações de Banco de Dados". Você sempre pode consultar essas etapas para obter ajuda, se necessário.



1.	Na parte superior da página de detalhes do Banco de Dados Autônomo, clique em Ações do Banco de Dados. Uma nova guia do navegador é aberta chamada Oracle Database Actions with Database Actions | Barra inicial exibida na parte superior da página.
o	Se esta página não for exibida, verifique se as janelas pop-up são permitidas no navegador.
o	Mantenha esta aba aberta durante todo o workshop. Se a sessão expirar, você sempre poderá entrar novamente.

2.	Se você for solicitado a entrar no banco de dados de destino, entre como o usuário ADMIN.
o	Se um administrador de locação forneceu um Banco de Dados Autônomo, obtenha a senha do administrador de locação.
o	Se você estiver usando um ambiente fornecido pela Oracle, digite a senha ADMIN que lhe foi fornecida.

3.	Na seção Desenvolvimento, clique em SQL.

4.	Feche as caixas de diálogo de aviso e ajuda.

5.	Revise a interface. Aqui estão as maneiras de usar as Ações de Banco de Dados durante o workshop:
o	No painel Navegador à esquerda, selecione tabelas do esquema HCM1 no banco de dados de destino.
o	Na planilha à direita, você executa comandos e scripts SQL.
o	Nas guias Resultado da Consulta e Saída do Script na parte inferior da página, você revisa os resultados da consulta e a saída gerada a partir da execução de scripts. 

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/1e554cdc-d947-4d33-8384-b2cbd7ee18d8)


Tarefa 5: Carregar dados de exemplo no banco de dados

Como usuário ADMIN no banco de dados, execute o script SQL load-data-safe-sample-data_admin.sql para carregar dados de exemplo no banco de dados  . Esse script cria várias tabelas com dados de exemplo que você pode usar 


para praticar com os recursos do Oracle Data Safe. Ele também gera atividade de banco de dados para o usuário  ADMIN.

1.	Baixe o script [load-data-safe-sample-data_admin.sql](https://objectstorage.us-ashburn-1.oraclecloud.com/p/AUKfPIGuTde04z4OnuaZN2EP0LxNl4hJWI2jZiTw23aWzSoa2_Byvs8OGPw20-dt/n/c4u04/b/livelabsfiles/o/security-library/load-data-safe-sample-data_admin.sql) e abra-o em um editor de texto, como o Bloco de Notas.

2.	Copie o script inteiro para a área de transferência e cole-o na planilha em Ações do Banco de Dados. A última linha do script é a seguinte:
selecione null como "End of script" de dual;

3.	Na barra de ferramentas, clique no botão Executar script  e aguarde até que o script termine de ser executado. Não se preocupe se vir algumas mensagens de erro no  separador Saída de Script. Eles são esperados na primeira vez que você executar o script.
o	O script leva alguns minutos para ser executado.
o	No canto inferior esquerdo, a roda dentada pode permanecer parada por cerca de um minuto e, em seguida, gira à medida que o script é processado. A saída do script é exibida após a conclusão da execução do script.
o	O script termina com a mensagem END OF SCRIPT.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/dd9e6323-dbc0-401f-8ed1-3516d58b6bbd)

4.	Para garantir que os dados de exemplo sejam carregados com êxito, no final da saída do script, examine a contagem de linhas para cada tabela no esquema HCM1.  As contagens devem ser as seguintes:
o	PAÍSES - 25 linhas
o	DEPARTAMENTOS - 27 linhas
o	FUNCIONÁRIOS - 107 fileiras
o	EMP_EXTENDED - 107 linhas
o	JOBS - 19 linhas
o	JOB_HISTORY - 10 linhas
o	LOCAIS - 23 linhas
o	REGIÕES - 4 linhas
o	SUPPLEMENTAL_DATA - 149 linhas

Se os resultados forem diferentes dos especificados acima, execute novamente o  script [load-data-safe-sample-data_admin.sql](https://objectstorage.us-ashburn-1.oraclecloud.com/p/VEKec7t0mGwBkJX92Jn0nMptuXIlEpJ5XJA-A6C9PymRgY2LhKbjWqHeB5rVBbaV/n/c4u04/b/livelabsfiles/o/data-management-library-files/load-data-safe-sample-data_admin.sql).

5.	Ações de Atualizar Banco de Dados: atualize a página do navegador e verifique se o esquema HCM1 está listado na primeira lista suspensa no  painel Navegador.

6.	Deixe o SQL | A guia Ações do Banco de Dados Oracle é aberta porque você retorna a ela ao longo deste workshop.  Retornar ao banco de dados autônomo | Guia Oracle Cloud Infrastructure.


LAP 2 (CADASTRE SEU BANCO DE DADOS)

Registrar um banco de dados autônomo com o Oracle Data Safe

Introdução

Para usar um banco de dados com o Oracle Data Safe, primeiro você precisa registrá-lo no Oracle Data Safe. Um banco de dados registrado é chamado de banco de dados de destino no Oracle Data Safe.
Comece explorando as opções para registrar bancos de dados de destino e, em seguida, registre seu banco de dados usando o assistente. Em seguida, navegue até Oracle Data Safe e visualize a lista de bancos de dados de destino registrados para confirmar se o seu está listado. Explore a Central de Segurança, que é o hub central do Oracle Data Safe, onde você pode acessar a Avaliação de Segurança, a Avaliação do Usuário, a Descoberta de Dados, o Mascaramento de Dados, a Auditoria de Atividades, os Alertas e o painel do Oracle Data Safe.


Tempo estimado de laboratório: 10 minutos

Objectivos
Neste laboratório, você irá:
•	Explore  as opções de  registro do banco de dados de destino
•	Registre seu banco de dados com o Oracle Data Safe usando o assistente
•	Acesse o Oracle Data Safe e visualize sua lista de bancos de dados de destino registrados
•	Explore a Central de Segurança

Pré-requisitos

Este laboratório pressupõe que você tenha:
•	Obteve uma conta Oracle Cloud 
•	[Prepare seu ambiente](https://oracle-livelabs.github.io/security/data-safe/workshops/paid/index.html?lab=prepare-environment&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598&customTrackingParam=:ow:lp:cpo::::RC_WWMK211125P00013:llid=598) para este workshop (consulte Prepare seu ambiente)

Suposições
•	Seus valores de dados provavelmente são diferentes daqueles mostrados nas capturas de tela.

•	Por favor, ignore as datas para os dados. As capturas de tela são feitas em vários momentos e podem diferir entre laboratórios e dentro de laboratórios.
Recolher todas as tarefas
Tarefa 1: Explorar as opções de registro do banco de dados de destino
Você tem três opções para registrar um Banco de Dados Autônomo em Infraestrutura Compartilhada com acesso seguro de qualquer lugar:
•	Use o link Registrar na  página Detalhes do Banco de Dados Autônomo (método de um clique sem interação).
•	Use o assistente Bancos de Dados Autônomos na página Visão geral do serviço Oracle Data Safe (método guiado com opções de personalização).
•	Registre manualmente seu banco de dados de destino na página Destinos Registrados (método avançado sem orientação).
1.	Retornar ao banco de dados autônomo |  Guia do navegador Oracle Cloud Infrastructure. Você parou pela última vez na  página de detalhes do Banco de Dados Autônomo.
Se você navegou para fora desta página: No menu de navegação, selecione Banco de Dados Oracle e, em seguida, Processamento Autônomo de Transações. Selecione o compartimento (se necessário) e clique no nome do banco de dados.

2.	Role a página para baixo e, em Segurança de dados, observe que há uma  opção Registrar. Por favor, não clique no link e, em vez disso, vamos ver as outras opções.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/05a09fd0-99f3-4503-b9c7-8316e120a179)

3.	No menu de navegação, selecione Banco de Dados Oracle e, em seguida, Data Safe. A  página Visão geral é exibida. Nesta página, há assistentes para registrar os seguintes tipos de bancos de dados. Para um Banco de Dados Autônomo em Infraestrutura Compartilhada com acesso seguro de qualquer lugar, use o assistente de Bancos de Dados Autônomos.
o	 Bancos de Dados Autônomos
o	Bancos de dados Oracle Cloud
o	Bancos de dados locais  Oracle
o	Bancos de dados Oracle  em computação
o	 Bancos de dados Oracle Cloud@Customer

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/96cc4296-819e-4400-85d9-5f689cdde47a)

4.	Em Data Safe à esquerda, selecione Bancos de Dados de Destino.
5.	À direita, clique em Registrar Banco de Dados. A partir daqui, você pode configurar os detalhes de registro. Esse método pressupõe que você já tenha concluído os pré-requisitos.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/6a25a787-0300-40a8-ab12-4a09760622d2)

6.	Clique em Cancelar.

Tarefa 2: Registrar seu banco de dados com o Oracle Data Safe usando o assistente


Para registrar um banco de dados diferente de um banco de dados ATP para este workshop, siga as instruções de registro específicas para seu tipo de banco de dados no guia Administrando o Oracle Data Safe. Consulte a  seção Saiba mais na parte inferior desta página.

1.	Clique em Registrar banco de dados via assistente. A página Visão geral é exibida.

2.	No bloco Bancos de Dados Autônomos, clique em Iniciar Assistente. A primeira página do assistente chamada Selecionar Banco de Dados é exibida.

3.	Na primeira lista suspensa, selecione seu banco de dados. Se necessário, clique em Alterar compartimento, selecione seu compartimento e selecione seu banco de dados.

4.	(Opcional) Altere o nome de exibição padrão do banco de dados de destino. Esse nome é exibido nos relatórios do Oracle Data Safe.

5.	(Opcional) Selecione um compartimento diferente no qual salvar o banco de dados de destino. Normalmente, você seleciona o compartimento no qual o banco de dados reside.

6.	(Opcional) Insira uma descrição para o banco de dados de destino.

7.	Observe a mensagem na parte inferior da página: O banco de dados selecionado está configurado para ser acessível com segurança de qualquer lugar. As etapas 2 ('Opção de conectividade) e 3 ('Adicionar regra de segurança') não são necessárias e serão ignoradas.  Se o banco de dados tiver um endereço IP privado, você precisará configurar um ponto de extremidade privado e regras de segurança do Oracle Data Safe.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/e1779f45-e145-4675-aff2-c2d89159d4ed)

8.	Clique em Avançar.

9.	Na página Revisar e Enviar, revise as informações. Para fazer uma alteração, você pode retornar à  página Selecionar Banco de Dados.


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/761d4de0-c0a5-4d33-b5d9-f529084fc412)

10.	Clique em Registrar. A página Progresso do Registro é exibida  brevemente e, em seguida, a página Detalhes do Banco de Dados de Destino é exibida.

11.	Aguarde até que o status do banco de dados de destino se transforme em ACTIVE, o que significa que o banco de dados de destino está totalmente registrado. Em seguida, revise as informações e opções fornecidas na página.

o	Você pode exibir/editar o nome e a descrição do banco de dados de destino.
o	Você pode exibir o Oracle Cloud Identifier (OCID), quando o banco de dados de destino foi registrado, o nome do compartimento para onde o banco de dados de destino foi registrado, o tipo de banco de dados (Banco de Dados Autônomo) e o protocolo de conexão (TLS). As informações variam dependendo  do tipo de  banco de dados de destino.
o	Você tem opções para editar os detalhes da conexão (alterar o protocolo de conexão), mover o registro do banco de dados de destino para outro compartimento, cancelar o registro do banco de dados de destino e adicionar tags.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/deb2d4f4-492b-41b4-b810-5f2c7a4f02ee)


Tarefa 3: Acessar o Oracle Data Safe e exibir sua lista de bancos de dados de destino registrados


1.	Na trilha na parte superior da página, clique em Bancos de Dados de Destino.

2.	Em Escopo da Lista, verifique se o compartimento está selecionado e desmarque Incluir compartimentos filho.  Seu banco de dados de destino registrado está listado à  direita.

o	Um banco de dados de destino com um status ACTIVE significa que ele está atualmente registrado no Oracle Data Safe.
o	Um banco de dados de destino com um status DELETED significa que ele não está mais registrado no Oracle Data Safe. A listagem é removida 45 dias após o cancelamento do registro do banco de dados de destino.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/ca9bd62b-8e79-4d3c-9c4a-6c5256d36b09)


Tarefa 4: Explorar a Central de Segurança


1.	Na trilha na parte superior da página, clique em Data Safe.
A página Visão geral é exibida.

2.	Em Central de Segurança à esquerda, clique em Painel e revise o painel. Role para baixo para ver todos os gráficos. Verifique se o compartimento está selecionado em Escopo da lista. Opcionalmente, você pode desmarcar Incluir compartimentos filho para que os dados no painel reflitam apenas os bancos de dados de destino em seu compartimento.

o	Na Central de Segurança, você pode acessar todos os recursos do Oracle Data Safe, incluindo o painel, a Avaliação de Segurança, a Avaliação do Usuário, a Descoberta de Dados, o Mascaramento de Dados, a Auditoria de Atividades e os Alertas.
o	Quando você registra um banco de dados de destino, o Oracle Data Safe cria automaticamente uma avaliação de segurança e uma avaliação do usuário para você. É por isso que os gráficos Avaliação de Segurança, Avaliação do Usuário, Uso de Recursos e Resumo de Operações no painel já têm dados.
o	Durante o registro, o Oracle Data Safe também detecta trilhas de auditoria no banco de dados de destino. É por isso que o gráfico Trilhas de auditoria  no painel mostra uma trilha de auditoria com o status Em transição para seu banco de dados autônomo. Posteriormente, você inicia essa trilha de auditoria para coletar dados de auditoria no Oracle Data Safe.

![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/1b501ac8-9f95-408d-b7ac-564c5fc3a7fc)


![image](https://github.com/marcellamarca/oraclepresentations/assets/115809719/10718fa8-ed5b-4afd-9106-e7c6fbacd942)


FINAL LAP 3 (TESTE SUAS HABILIDADES COM AUDIT)


Auditar a atividade do banco de dados

Introdução
No Oracle Data Safe, você pode provisionar políticas de auditoria em seus bancos de dados de destino e coletar dados de auditoria no repositório do Oracle Data Safe. Há políticas de auditoria básicas, de administrador, de usuário, pré-definidas e personalizadas da Oracle, bem como políticas de auditoria projetadas para ajudar sua organização a atender aos padrões de conformidade. Quando você registra um banco de dados de destino, o Oracle Data Safe cria automaticamente um perfil de auditoria, uma política de auditoria e trilhas de auditoria relevantes para o banco de dados de destino.

Comece revisando as configurações globais no Oracle Data Safe. Em seguida, revise o perfil de auditoria, a(s) faixa(s) de auditoria e a política de auditoria que são criadas automaticamente para o banco de dados de destino. Inicie a coleta de dados de auditoria no banco de dados de destino e provisione algumas políticas de auditoria. Analise os eventos de auditoria, exiba relatórios, crie um relatório de auditoria personalizado e baixe o relatório de auditoria personalizado como um PDF.
Tempo estimado de laboratório: 20 minutos
Objetivos

Neste laboratório, você irá:

•	Revise as configurações globais do Oracle Data Safe
•	Revisar o perfil de auditoria do banco de dados de destino
•	Revise a política de auditoria do banco de dados de destino
•	Revise a(s) pista(s) de auditoria do banco de dados de destino
•	Exibir a quantidade de registros de auditoria disponíveis no banco de dados de destino para a(s) pista(s) de auditoria descoberta(s)
•	Iniciar coleta de dados  de auditoria
•	Revise o  painel Auditoria de atividades
•	Provisionar políticas de auditoria no banco de dados de destino
•	Analisar os eventos de auditoria do banco de dados de destino
•	Exibir o relatório Todas as  atividades
•	Criar um  relatório de auditoria personalizado
•	Gerar e baixar um relatório de auditoria personalizado como PDF
•	Exibir o histórico do relatório de auditoria 
•	Agende seu relatório de auditoria personalizado

Tarefa 1: Revisar as configurações globais do Oracle Data Safe

1.	Acesse a página Visão geral do Oracle Data Safe  clicando em Data Safe na  trilha na parte superior da página.

2.	Em Data Safe, clique em Configurações.

3.	 Revise as configurações globais.

o	Cada serviço regional do Oracle Data Safe em uma locação tem configurações globais para uso pago, período de retenção on-line e período de retenção de arquivamento.
o	As configurações globais são aplicadas a todos os bancos de dados de destino, a menos que seus perfis de auditoria os substituam.
o	Por padrão, o uso pago é habilitado para todos os bancos de dados de destino, o período de retenção online é definido como o valor máximo de 12 meses e o período de retenção de arquivamento é definido como o valor mínimo de 0 meses. Observe que você não pode habilitar o uso pago para uma conta de avaliação gratuita.












