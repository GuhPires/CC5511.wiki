A partir de todas as informações coletadas, conseguimos não só decidir as funcionalidades mas também modelamos todos o processos que deverão ser seguidos pelo App:

![Diagrama App Nutrição - Solução](https://github.com/user-attachments/assets/a3ab7562-1289-4826-a451-e9c0a39c447e)

Para melhor entendimento e visualização, os tópicos abaixo irão abordar cada etapa dessa modelagem demonstrada pelo diagrama apresentado acima.

## Cadastro
O processo de cadastro deve ser simples e direto, possibilitando não só o fácil acesso ao app mas também evitando qualquer barreira que faça com que o usuário abandone no meio do processo. Tanto o cadastro de _Nutricionista_ quando o do _Paciente_ é iniciado pelo nutricionista, entretanto ambos tem acessos separados.

![Cadastro](https://github.com/GuhPires/CC5511/blob/main/Diagrama%20Cadastro.png)

## Acesso
O controle de login é bem simples e praticamente idêntico a qualquer outro software/app existente: verifica os dados enviados e compara com as informações encontradas no banco de dados para assim permitir o acesso ao App.

![Acesso](https://github.com/GuhPires/CC5511/blob/main/Diagrama%20Acesso.png)

## Pagamento
Nosso cliente principal é o Nutricionista, pois entendemos a importância do acompanhamento médico para que os objetivos dos pacientes sejam alcançados, por isso **Nutricionistas selecionam um plano recorrente para serem ativos na plataforma e poder cadastrar pacientes**, pacientes então que então usam o App gratuitamente **enquanto relacionados com um Nutricionista ativo**, entretanto possibilitamos que o Paciente também faça o pagamento para fazer um "auto-acompanhamento" (registrar refeições e outras funcionalidades).

![Assinatura](https://github.com/GuhPires/CC5511/blob/main/Diagrama%20Assinatura.png)

### Recorrência de Pagamento
![Recorrência](https://github.com/GuhPires/CC5511/blob/main/Diagrama%20Recorre%CC%82ncia.png)

### Cancelamento
![Cancelamento](https://github.com/GuhPires/CC5511/blob/main/Diagrama%20Cancelamento.png)

## Sistema de Acompanhamento
Este é o sistema principal do App, todas as funcionalidades giram em torno da engine de acompanhamento que permite o cadastro, edição de dieta e entre outras informações do paciente. Todas as alterações são notificadas com as informações necessárias para que o Nutricionista consiga entender o que foi exigido para assim realizar alterações parciais ou completas.

### Cadastro e Edição de Dieta
![Dieta](https://github.com/GuhPires/CC5511/blob/main/Diagrama%20Dieta.png)

### Alteração de Dados e Informações do Paciente
![Informações](https://github.com/GuhPires/CC5511/blob/main/Diagrama%20Informac%CC%A7o%CC%83es.png)
