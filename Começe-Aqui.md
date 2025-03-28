# Sobre o Projeto
Esse é um projeto desenvolvido durante as aulas de laboratório da matéria de Engenharia de Software (CC5511) do Centro Universitário FEI (Campus SBC) que consiste na criação (teórica) de um software, demonstrando as etapas necessárias para seu desenvolvimento seguindo o que é passado durante as aulas de teoria.

Nesta página você poderá acompanhar todas as etapas que compõem o desenvolvimento do software além de informações textuais e gráficas sobre seu funcionamento e estratégias utilizadas, onde cada tópico representa um ponto exigido durante as entregas.

# Escolhendo um tema
Analisando o contexto social dos próprios integrantes do grupo e de pessoas próximas, detectamos que muitas dessas pessoas têm um problema em comum quando o assunto é dieta e exercícios físicos e, em grande maioria, se queixaram sobre o fato de não conseguirem seguir as exigências das dietas passadas pelos nutricionistas, seja por problemas com os alimentos ou por não se enquadrarem em uma nova rotina.

Por conta disso, decidimos criar um App onde o paciente consegue pedir alterações de dieta, cadastrar refeições e ter um controle mais preciso em relação a sua meta pessoa (emagrecimento, treinamento, etc), tudo isso com o acompanhamento quase que em tempo real do seu nutricionista. A ideia central é diminuir as barreiras encontradas pelos pacientes ao tentar seguir uma nova dieta, então ao invés deste ser obrigado a esperar até a próxima consulta o paciente consegue pedir alterações em sua dieta diretamente pelo App, facilitando assim o prosseguimento do tratamento e até mesmo aumentando as chances de atingir sua meta pessoal. Pensamos também no lado do nutricionista, a ideia é que este consiga enviar, acompanhar e alterar dietas de seus pacientes diretamente pelo App, centralizando todas as informações necessárias em um único lugar.

## Mapeando os Processos
Para podermos desenvolver algo que realmente fosse útil para ambos os lados, mapeamos o processo de atendimento e acompanhamento entre o nutricionista e um paciente comum:

![Diagrama App Nutrição - Pré-Solução](https://github.com/user-attachments/assets/f808dc33-29cc-4caf-9fa2-794f809af412)

Pode ser claramente observado a ineficiência do acompanhamento no meio tradicional, onde o paciente deve aguardar até a próxima consulta para que este possa pedir alterações de dieta ou até mesmo para simplesmente comentar sobre o que aconteceu desde a última consulta, o que exige um trabalho maior pois deve-se lembrar tudo o que ocorreu nesse período, o que cria um grande risco de o paciente esquecer alguma informação durante a consulta.

Alguns nutricionistas utilizam redes sociais ou aplicativos de comunicação em tempo real (como o WhatsApp, por exemplo) para diminuir esse problema de comunicação, entretanto é consensual entre entre pacientes e médicos que não é a ferramenta correta para um acompanhamento efetivo e muito menos para a troca de informações médicas.

# Modelagem do Processo de Negócio
A partir de todas as informações coletadas, conseguimos não só decidir as funcionalidades mas também modelamos todos o processos que deverão ser seguidos pelo App:

![Diagrama App Nutrição - Solução](https://github.com/user-attachments/assets/a3ab7562-1289-4826-a451-e9c0a39c447e)

Para melhor entendimento e visualização, os tópicos abaixo irão abordar cada etapa dessa modelagem demonstrada pelo diagrama apresentado acima.

## Cadastro
O processo de cadastro deve ser simples e direto, possibilitando não só o fácil acesso ao app mas também evitando qualquer barreira que faça com que o usuário abandone no meio do processo. Tanto o cadastro de _Nutricionista_ quando o do _Paciente_ é iniciado pelo nutricionista, entretanto ambos tem acessos separados.

### Nutricionista

### Paciente

## Acesso
O controle de login é bem simples e praticamente idêntico a qualquer outro software/app existente: verifica os dados enviados e compara com as informações encontradas no banco de dados para assim permitir o acesso ao App.

## Pagamento
Nosso cliente principal é o Nutricionista, pois entendemos a importância do acompanhamento médico para que os objetivos dos pacientes sejam alcançados, por isso **Nutricionistas selecionam um plano recorrente para serem ativos na plataforma e poder cadastrar pacientes**, pacientes então que então usam o App gratuitamente **enquanto relacionados com um Nutricionista ativo**, entretanto possibilitamos que o Paciente também faça o pagamento para fazer um "auto-acompanhamento" (registrar refeições e outras funcionalidades).

### Nutricionista

### Paciente

### Recorrência de Pagamento

### Cancelamento

## Sistema de Acompanhamento
Este é o sistema principal do App, todas as funcionalidades giram em torno da engine de acompanhamento que permite o cadastro, edição de dieta e entre outras informações do paciente. Todas as alterações são notificadas com as informações necessárias para que o Nutricionista consiga entender o que foi exigido para assim realizar alterações parciais ou completas.

### Cadastro e Edição de Dieta

### Alteração de Dados e Informações do Paciente
