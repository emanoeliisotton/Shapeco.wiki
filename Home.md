# SHAPECÓ - Sistema de dietas e treinos.


# Nome dos desenvolvedores:

 Camile F. Piassa

 Emanoeli T. Isotton

 João Vitor Guerguen

 Jorge Gabriel S. Lima


# Introdução:

## Resumo do Projeto - Descrição textual:

O usuário irá baixar o aplicativo SHAPECO e irá fazer seu cadastro no mesmo, irá preencher seus dados básicos pessoais e escolher se deseja gerar uma dieta e/ou treino, ao selecionar tais opções, podendo escolher as duas, o usuário irá dentro de um formulário informar seus dados fisiológicos, específicos para cada opção e a partir de tais informações o aplicativo irá gerar a dieta e/ou treino. 
O aplicativo em conjunto com profissionais de educação física e nutrição terá parâmetros pré-estabelecidos que irão identificar o que é necessário para cada usuário de acordo com o que o mesmo preencheu nos seus dados.
Caso o usuário queira algo mais personalizado, o aplicativo irá possuir uma lista de contatos de profissionais localizado em sua região, vinculada ao sistema, para o mesmo considerar a contratação de profissionais especializados na área e receber uma melhor orientação.

### Características gerais do aplicativo SHAPECÓ

O aplicativo SHAPECO é uma plataforma voltada para o bem-estar, condicionamento físico e saúde dos usuários. Ele oferece uma série de recursos e funcionalidades, incluindo:

**1. Cadastro de Usuário:** O aplicativo permite que os usuários se cadastrem, fornecendo informações básicas pessoais.

**2. Opções de Escolha:** Os usuários têm a opção de escolher entre gerar uma dieta, treino ou ambos.

**3. Preenchimento de Dados Fisiológicos:** Os usuários, ao selecionar a opção de dieta e/ou treino, devem preencher informações fisiológicas específicas relacionadas a essas escolhas. Isso pode incluir altura, peso, idade, nível de atividade física, metas de fitness, restrições alimentares, etc.

**4. Geração de Dieta e/ou Treino:** Com base nas informações fornecidas pelo usuário, o aplicativo utiliza parâmetros pré-estabelecidos, possivelmente desenvolvidos em conjunto com profissionais de educação física e nutrição, para criar um plano de dieta e/ou treino personalizado.

**5. Personalização:** Caso o usuário deseje um nível de personalização mais alto, o aplicativo oferece a opção de entrar em contato com profissionais de educação física e nutrição que estão localizados na região do usuário. Isso permite ao usuário considerar a contratação de profissionais especializados para obter orientação personalizada e direcionada.

O aplicativo SHAPECO parece ser uma ferramenta abrangente que utiliza a tecnologia e o conhecimento de profissionais da área de saúde e condicionamento físico para ajudar os usuários a atingir seus objetivos de forma mais eficaz. Além disso, ao fornecer uma lista de profissionais locais, ele oferece a opção de buscar orientação especializada e suporte presencial, se necessário.

## Plataforma de desenvolvimento

Para colaborar efetivamente no desenvolvimento do sistema, os desenvolvedores devem ter acesso a hardware adequado. Recomenda-se o seguinte conjunto de equipamentos:

**1. Computador Pessoal:** Um computador pessoal (PC) ou laptop é essencial para o desenvolvimento. Ele deve ser capaz de executar as ferramentas de desenvolvimento e proporcionar um ambiente de trabalho confortável.

**2. Figma:** Acesso a um projeto dentro do Figma será essencial, pois lá será incluído os mockups com todas as padronização de todas as telas presentes no aplicativo. 

**3. Sistema Operacional:** O aplicativo é baseado em JavaScript e React Native e é compatível com uma variedade de sistemas operacionais, incluindo Windows, macOS e Linux. Certifique-se de ter um sistema operacional compatível.

**4. Servidor Web:** Você precisará de um servidor web para executar o sistema localmente.

**5. JavaScript:** O sistema é escrito em JavaScript, portanto, é necessário ter o JS instalado no seu servidor. 

**6. ReactNative:** O framework utilizado no aplicativo é o ReactNative.

**7. Git:** O controle de versão é gerenciado usando o Git. Certifique-se de ter o Git instalado para clonar o repositório, fazer contribuições e acompanhar as atualizações.

**8. Ambiente de Desenvolvimento Integrado (IDE):** Embora você possa usar um editor de texto simples, recomenda-se o uso de um IDE para JavaScript, como o Visual Studio Code, ou algum outro de sua preferência para facilitar o desenvolvimento.

**9. Emulador para testes:** Tenha emuladores que suportem a execução do aplicativo para testar o sistema e verificar a experiência do usuário. 

## Plataforma de operação

A plataforma de operação refere-se ao ambiente em que o sistema ou aplicativo é executado no equipamento do cliente ou usuário. Para o sistema de montagem de dietas e treinos e, inicialmente o sistema será disponibilizado em dispositivos móveis, suportando Android e IOS.

Operação para dispositivos móveis.

## Definições e siglas

- Não se aplica.

## Perspectiva do produto

### Modos de operação
***

O aplicativo SHAPECO opera em dispositivos móveis sendo compatível com IOS e ANDROID.

**Acesso via Navegador Web**

Os clientes/usuários podem acessar o aplicativo baixando o por meio da loja de aplicativos padrão do SO do dispositivo móvel do usuário com uma conexão à Internet. As principais características deste modo de operação incluem:

1. **Multiplataforma**: O sistema é compatível com diversos sistemas operacionais, incluindo iOS e Android.

2. **Interface de Usuário Amigável**: A interface de usuário é otimizada para proporcionar uma experiência intuitiva e eficaz, independentemente do tamanho da tela do dispositivo utilizado.

3. **Acesso Seguro**: Os usuários acessam o sistema por meio de autenticação segura, garantindo a proteção de dados e informações sensíveis.

4. **Atualizações Contínuas**: O sistema pode ser atualizado de forma transparente e regular para fornecer novas funcionalidades e melhorias de segurança.

### Requisitos de adaptação ao ambiente
Aspectos legais para aderência a legislação, ambiente de operação crítica como indústria,
automação, protocolos de comunicação específicos.
Definem-se aqui possíveis requisitos de adaptação do produto aos ambientes particulares onde
ele será implantado. Por exemplo, parâmetros e métodos de configuração requeridos para
ambientes específicos devem ser descritos aqui.

## Funções do produto

Nesta seção, descreveremos as funções do produto, ou seja, as principais capacidades e características que o aplicativo deve oferecer. Cada função será detalhada por meio de requisitos específicos, identificados como R1.1, R1.2, etc.

**R1.1 - Criar acesso ao aplicativo**

**Descrição:** Após a instalação do APP no dispositivo móvel o aplicativo irá trazer uma tela de login, sendo possível escolher entre acessar uma conta ou cadastrar um nova. Durante o cadastros o aplicativo trará perguntas de dados simples e pessoais do usuário como, nome, idade, e-mail, número de telefone, endereço e usuário e senha.

**R1.2 - Realizar login**

**Descrição:** O aplicativo irá fornecer uma tela de login, sendo possível que o cliente através do usuário e senha criados no cadastro, realize o login no APP, ao realizar serão informados todos os dados e configurações já feitas pelo usuário, sendo possível que o mesmo visualize seu treino ou dieta, possibilitas de ofertas de alimentos e profissionais vinculados ao sistema.

**R1.3 - Optar entre treino e dieta**

**Descrição:** O aplicativo após preenchimento dos dados básicos trará uma tela com possibilidade de escolha para o usuário aonde o mesmo deverá escolher entre dieta e/ou treino. 

**R1.3 - Preencher dados fisiológicos**

**Descrição**: Quando escolhida a opção 'Treino' o sistema trará a tela de dados fisiológicos, aonde perguntas especificas sobre as condições de saúde do usuário serão feitas, como, 'Histórico de problemas cardíacos?', 'Histórico de problemas respiratórios?', 'Altura', 'Peso', entre outros dados que serão capazes de a partir disso processar um plano de treino de acordo com as necessidades do usuário.

**R1.4 - Gerar plano de treinos**

**Descrição:** A partir do fornecimento dos dados fisiológicos o sistema irá realizar o processamento dos mesmo e então informar o melhor plano de treino ao usuário.

**R1.5 -Preenchimento de dados nutricionais**

**Descrição**: Quando escolhida a opção 'Dieta' o sistema trará a tela de dados nutricionais, aonde perguntas especificas sobre as condições de saúde do usuário serão feitas, como, 'Alergias', 'Intolerâncias', 'Peso', 'Altura', entre outros dados que serão capazes de a partir disso processar uma dieta de acordo com as necessidades do usuário.

**R1.6 - Gerar plano de dieta**

**Descrição:** A partir do fornecimento dos dados nutricionais o sistema irá realizar o processamento dos mesmo e então informar o melhor plano de dieta ao usuário.

**R1.7 - Apresentar comparações dos itens das dietas**

**Descrição**: O sistema deve gerar relatórios detalhados sobre as solicitações de compra, o desempenho dos fornecedores, os materiais mais frequentemente solicitados e outras métricas úteis. Esses relatórios ajudarão na tomada de decisões e no gerenciamento de materiais.

**R1.8 - Apresentar dados de profissionais integrados**

**Descrição**: O sistema deve permitir a comunicação eficaz entre os almoxarifes e os fornecedores por meio de notificações automatizadas e mensagens internas no sistema. Isso garantirá uma colaboração eficiente.

**R1.9 - Segurança e Autenticação**

**Descrição**: O sistema deve garantir a segurança dos dados e informações confidenciais. Os usuários devem ser autenticados de forma segura e ter acesso somente às funções relevantes às suas atribuições.

**R1.11 - Personalização**

**Descrição**: O sistema deve permitir a personalização das preferências e configurações dos usuários, como notificações, idioma e layout.

## Características dos usuários
Recentemente a saúde e estética, aliada a prática de musculação, esportes e atividades físicas no geral, receberam um holofote muito grande das redes sociais, conscientizando e estimulando esse movimento, atingindo todas as faixas etárias, todavia em especial os jovens e adultos de ambos os gêneros, transcendendo limitações de regionalidade e classe social. Há uma grande disseminação de informações para esta grande massa, entretanto em meio a tantas informações, pessoas leigas e que estão "entrando neste mundo" agora, podem acabar recebendo informações divergentes, muitas vezes contraditórias, quanto ao ganho de massa, emagrecimento e condicionamento, isso porque há diversos biotipos, diversas técnicas que podem ser adaptadas para cada indivíduo, portanto o Shapecó tem a proposta de direcionar informações adaptadas e precisas para este usuário. 
Para a utilização da plataforma não será necessária proficiência na área da informática, visto que o APP fará um direcionamento de informações, baseados em respostas do questionário inicial, parâmetros pré-definidos pelos profissionais da área, os quais darão embasamento ao projeto, não havendo muitas opções dentro da plataforma, desta forma dificilmente o usuário ficará perdido dentre as funcionalidades. 


## Restrições
Como Lei Geral de proteção de dados, por exemplo.
Descrevem-se aqui aspectos técnicos e gerenciais que possam limitar as opções dos
desenvolvedores, tais como restrições legais.

## Hipóteses de trabalho
Por exemplo: Sistema operacional, versão de ferramentas de software, licenças de bibliotecas e
de subsistemas. Descrevem-se aqui fatores que não são restrições limitativas do desempenho,
como na subseção anterior, mas fatores cuja alteração requer modificações na ER, como, por
exemplo, versão a ser utilizada do ambiente operacional ou plataforma de desenvolvimento.

# Requisitos específicos

## Interfaces externas

### Visão geral
Tipos de interface, relatórios, gráficos, dashboards.
Descreve-se aqui, de forma detalhada, todas as entradas e saídas do produto.

### Requisitos para interfaces gráficas de usuário
Mockups e wireframes.
Sugere-se, no caso de interfaces gráficas, a inclusão dos seguintes elementos:
a. Um esboço do layout gráfico sugerido para a interface.
b. Uma descrição dos relacionamentos com outras interfaces.
c. Um diagrama de estados/atividades, caso necessário para melhor entender-se o
comportamento requerido da interface.
d. Uma lista dos campos de dados da interface.
e. Uma lista dos comandos da interface.
f. BPM.

## Requisitos funcionais

### Diagramas de casos de uso
Modelo UML de Casos de Uso.
Incluir todos os casos de uso que se pretende implementar em uma liberação. Pode-se incluir
ainda um certo caso de uso e seus relacionamentos, todos os casos de uso para um certo ator.

### Fluxos dos casos de uso
Casos de Uso Expandidos e Diagramas de Atividades.
a. Pré-condições para a realização do caso de uso.
b. Fluxo principal do caso de uso (sucesso), descrito na forma de uma sequência de
passos.
c. Fluxos alternativos do caso de uso.
d. Descrições mais formais, como diagramas de estado ou de atividade, se a
complexidade do caso de uso exigir.
e. Observações.

## Requisitos não-funcionais

### Requisitos de desempenho
Velocidade de banda, tempo de resposta das interfaces e/ou impressão de relatórios.
Requisitos de desempenho devem ser especificados de forma quantitativa e mensurável.

### Requisitos de dados persistentes
Sistemas de gerenciamento de banco de dados e modelo de persistência.
Descrevem-se aqui estruturas lógicas de dados persistentes, que mantém seu valor após a
execução do programa e que sejam usadas pelo produto. Cada estrutura de dados pode ser,
por exemplo, um arquivo convencional ou uma tabela em um banco de dados.
Obs.: Incluir aqui o modelo de banco de dados.

### Restrições ao desenho
Restrições de projeto impostas por padrões externos, com influência da legislação, tipo
legislação fiscal municipal, estadual e federal.

### Atributos de Qualidade
Indica os atributos de qualidade, seguindo as características e sub características
recomendadas pela norma [ISO-9126](https://drive.google.com/open?id=14-
OfxrvT5pD4sblFt234r8NPBNwt2HmG) ou mais atual.

## Objetos/Classes

### Modelo Conceitual
Ou Classes de Análise, ou Modelo de Domínio. São sinônimos para: Classes, Associações,
nomes das associações, Multiplicidades e Atributos, mas sem métodos.

### DSS – Diagramas de Sequência do Sistema
Eventos e Operações de Casos de Uso, denotando as mensagens entre os objetos do domínio
para atender ao Caso de Uso).

### Contratos (das Operações do DSS)

### Classes de Implementação
Ou comumente denominado genericamente de Diagrama de Classes, com: Classes,
Associações, nomes das associações, Multiplicidades, Atributos e com Métodos. Atribuição de
responsabilidades com GRASP (General Responsibility Assignment Software Patterns) que são
um conjunto de princípios e diretrizes para atribuição de responsabilidades em projetos de
software orientados a objetos.

# Análise de UCP
As tabelas de escopo de valor do produto e tempo de desenvolvimento com Use Case Points -
UCP.

Incluir: 

- Design Thinking
- Matriz CSD
- BPMN

# Referências
IEEE Std. 830 – 1993. IEEE Recommended Practice for Software Requirements Specifications.
IEEE ISO/IEC/IEEE 29148 – 2011. IEEE Systems and software engineering — Life cycle processes
— Requirements engineering.