# Modelo de Processo de Software
Desenvolvimento Incremental em grande parte do projeto para podermos receber feedback ao longo do caminho, entretanto por necessitar de um gateway de pagamento, utilizaremos o método da Integração e Configuração evitando assim o desperdício de recursos e a perda de contexto por conta da complexidade necessária para a criação dessa parte em específico (tanto legalmente quanto tecnologicamente).

# Stakeholders
## Nutricionistas (Usuários principais – prestadores de serviço)
Terão uma plataforma mais eficiente para acompanhar e orientar seus pacientes, reduzindo a necessidade de consultas presenciais frequentes. O sistema pode aumentar a fidelização dos pacientes e otimizar o tempo dos profissionais.

## Pacientes (Usuários principais – clientes finais)
Terão um acompanhamento mais próximo e personalizado, podendo pedir alterações de dieta (por quaisquer motivos), registrar refeições e adicionar observações. Isso pode aumentar a adesão às dietas prescritas e melhorar os resultados desejados.

## Clínicas e Consultórios de Nutrição (stakeholders indiretos)
Caso nutricionistas de uma clínica utilizem o app, isso pode aumentar a credibilidade do estabelecimento e melhorar a satisfação dos pacientes.

## Órgãos Reguladores (stakeholders indiretos)
Como o app envolve dados de saúde, ele precisa seguir regulamentações como a LGPD (Lei Geral de Proteção de Dados) no Brasil. Isso pode impactar na forma como os dados são armazenados e compartilhados.

# Coleta de Requisitos
Pensamos em duas técnicas de coleta de requisitos, Entrevistas com os stakeholders diretos (nutricionistas e pacientes) e também a Etnografia para que possamos melhor detectar funcionalidades que sejam uteis e desejadas por ambos.

# Requisitos Funcionais
## Cadastro e Autenticação
* O app deve permitir o cadastro de nutricionistas e pacientes.
* Deve haver autenticação via e-mail, senha e/ou login social (Google, Apple, etc.).
* Nutricionistas precisam validar seu registro profissional antes de acessar a plataforma.

## Perfis de Usuários
* Nutricionistas devem poder configurar seu perfil com especializações e dados pessoais.
* Pacientes devem poder inserir informações como peso, altura, metas e restrições alimentares.

## Acompanhamento de Dieta e Metas
* Nutricionistas devem poder criar planos alimentares personalizados para cada paciente.
* Pacientes devem visualizar e marcar refeições conforme forem seguindo a dieta.
* Gráficos de progresso devem mostrar evolução das dietas, calorias consumidas, entre outros indicadores.

## Relatórios e Feedbacks
* Nutricionistas devem receber relatórios sobre a adesão do paciente ao plano alimentar.
* O app deve permitir feedbacks rápidos (ex.: "Trocar item", "Alérgico", "Preciso de ajustes").

## Sistema de Pagamentos
* O app deve permitir pagamentos via cartão de crédito, boleto e Pix para assinaturas.
* Emissão de faturas e recibos para pacientes.

## Segurança e LGPD
* Implementação de criptografia para proteger dados sensíveis dos pacientes.
* Cumprimento da LGPD para armazenamento e compartilhamento de informações.
* Opção para usuários solicitarem exclusão de dados.

# Requisitos Não Funcionais
## Desempenho e Escalabilidade
* O app deve ser capaz de suportar 1000+ usuários simultâneos sem perda significativa de desempenho.
* O sistema deve escalar automaticamente conforme o número de usuários cresce.

## Usabilidade e Experiência do Usuário (UX/UI)
* O design deve ser intuitivo, permitindo que um usuário novo compreenda suas funções em menos de 5 minutos.
* Deve ser acessível para diferentes perfis de usuários, incluindo pessoas com dificuldades visuais (ex.: suporte a VoiceOver e TalkBack).
* Interface responsiva para smartphones, tablets e web.

## Confiabilidade e Disponibilidade
* O sistema deve estar disponível 99,9% do tempo (SLA de alta disponibilidade).
* Em caso de falha, o tempo máximo de recuperação deve ser de menos de 5 minutos.

## Segurança e Privacidade (LGPD)
* O app deve seguir a LGPD (Lei Geral de Proteção de Dados) no Brasil.
* Todos os dados sensíveis (mensagens, informações nutricionais) devem ser criptografados em trânsito (durante requisição) e em repouso (Banco de Dados).
* Somente nutricionistas autorizados podem acessar os dados dos pacientes.
* O app deve permitir que usuários solicitem a exclusão de seus dados a qualquer momento.
* Autenticação segura com OAuth 2.0 e autenticação multifator (MFA) opcional.

## Compatibilidade e Integração
* O app deve ser compatível com Android (API 26+) e iOS (iOS 14+).

## Manutenibilidade e Extensibilidade
* O código deve ser modular para facilitar atualizações e implementação de novas funcionalidades sem afetar o funcionamento geral.

# Regras de Negócio
## Cadastro e Autenticação
* Apenas nutricionistas certificados podem se cadastrar na plataforma.
* O sistema deve exigir um número de registro válido (CRN) para validar o profissional.
* Pacientes podem se cadastrar sem necessidade de validação profissional.
* Todos os usuários devem aceitar os termos de uso e política de privacidade antes de utilizar o app.

## Gestão de Perfis e Dados de Saúde
* Nutricionistas podem editar e atualizar seu perfil profissional (ex.: especializações, dados pessoais).
* Pacientes devem informar peso, altura, restrições alimentares e objetivos (ex.: emagrecer, ganhar massa).
* O paciente pode atualizar seus dados a qualquer momento, mas o histórico deve ser mantido para fins de acompanhamento.
* Nutricionistas só podem acessar os dados de pacientes que autorizaram o vínculo com eles.

## Acompanhamento da Dieta e Metas
* Nutricionistas podem criar e editar planos alimentares personalizados para seus pacientes.
* Os pacientes devem seguir e registrar suas refeições conforme o plano nutricional.
* Caso o paciente não registre suas refeições dentro do horário previsto, o app pode enviar um lembrete automático.
* Se um paciente descumprir a dieta várias vezes, o sistema pode sugerir um ajuste no plano alimentar ou uma consulta extra.

## Pagamentos e Assinaturas
* Caso um pagamento não seja confirmado, o acesso do paciente a funcionalidades premium pode ser suspenso já o nutricionista perde acesso a plataforma.

## Segurança e Privacidade de Dados
* Somente nutricionistas e pacientes envolvidos podem acessar dados pessoais e planos alimentares.
* O app deve permitir que nutricionistas exportem relatórios de acompanhamento de seus pacientes.

# Histórias de Usuário
## Cadastro e Autenticação
* Como paciente, quero criar uma conta no app informando meus dados básicos, para poder acessar os serviços.
* Como nutricionista, quero me cadastrar no app e validar meu CRN, para comprovar que sou um profissional qualificado.
* Como paciente, quero poder autorizar o vinculo de um nutricionista no app, para iniciar o acompanhamento da minha dieta.
* Como nutricionista, quero poder cadastrar e vincular meus pacientes no app, para iniciar o acompanhamento de dieta.
* Como usuário, quero recuperar minha senha caso a esqueça, para não perder o acesso à plataforma.
* Como usuário, quero fazer login rapidamente com minha conta Google ou Apple, para facilitar o acesso.

## Gerenciamento de Perfis
* Como paciente, quero inserir meu peso, altura, objetivos e restrições alimentares, para que meu nutricionista crie um plano alimentar adequado
* Como nutricionista, quero personalizar meu perfil profissional com minha foto e especialização, para que os pacientes saibam mais sobre mim.
* Como paciente, quero atualizar meus dados de saúde conforme minha evolução, para que meu plano alimentar seja ajustado.

## Criação e Acompanhamento da Dieta
* Como nutricionista, quero criar um plano alimentar personalizado para cada paciente, para que ele siga corretamente a dieta.
* Como paciente, quero visualizar minha dieta diária organizada por refeições, para saber exatamente o que devo comer.
* Como paciente, quero marcar as refeições que já fiz, para acompanhar meu progresso na dieta.
* Como nutricionista, quero acessar um relatório do paciente para ver seu progresso e adesão à dieta, para ajustar o plano alimentar se necessário.
* Como paciente, quero receber lembretes das refeições no horário certo, para não esquecer de seguir a dieta.

## Pagamentos e Assinaturas
* Como usuário (paciente ou nutricionista), quero pagar minha consulta diretamente pelo app, para evitar problemas com pagamentos manuais.
* Como usuário (paciente ou nutricionista), quero ser avisado quando um pagamento não for processado, para resolver rapidamente o problema.

## Segurança e Privacidade
* Como usuário, quero que meus dados sejam protegidos com autenticação segura, para evitar acessos indevidos.
* Como paciente, quero poder excluir minha conta e meus dados, para garantir minha privacidade conforme a LGPD.
* Como nutricionista, quero acessar apenas as informações dos pacientes que aceitaram meu acompanhamento, para respeitar a privacidade deles.

# Protótipo da Aplicação
Para o melhor entendimento do fluxo e demonstrar visualmente as funcionalidades do software fizemos um protótipo que está disponível [nesse link](https://www.figma.com/design/SJ7uclBsWQOf429xYYSBzW/NutriTracker?node-id=0-1&t=sn98FcRS9BhFs0qg-1) 