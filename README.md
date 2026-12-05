> [!NOTE]
> **Nota sobre Crédito Institucional e Fomento:** A presença do logotipo do **CNPq** neste projeto atende a uma solicitação da idealizadora.
>
> **Esclarece-se, para fins de transparência acadêmica, que o desenvolvimento técnico e  a arquitetura de dados foram realizados de forma independente pela aluna responsável, a qual não possui bolsa de pesquisa, auxílio financeiro ou fomento direto por parte da referida agência ou de outras instituições.**


# projeto-hemodepressao\
**Projeto HemoDepressão — Protótipo de Software**\
**Software desenvolvido para fins acadêmicos e institucionais, sem registro formal de patente ou licença comercial vinculada.**\
**Objetivo:** Digitalizar e automatizar a aplicação do Inventário de Autoavaliação de Depressão para pacientes em tratamento de hemodiálise. A solução busca promover a inclusão digital de forma acessível e clinicamente relevante, com arquitetura preparada para futura integração aos sistemas institucionais do Ministério da Saúde.

**Idealização / Concepção:** Profa. Dra. Fabiana de Souza Orlandi\
**Desenvolvimento Low-Code (End-to-End) e UI/UX Design:** Rita de Cassia Zanetti Marchi\
**Instituição:** Universidade Federal de São Carlos (UFSCar)\
**Front-end / Interface:** Microsoft Power Apps\
**Linguagem de Fórmulas:** Power Fx\
**Microsoft Power Platform (Web, Android e iOS via Power Apps Mobile)**\
**Banco de Dados: Microsoft SharePoint (Listas Relacionais)**

**Status atual:** Pausado. No aguardo de etapas futuras (MVP funcional concluído)\
**Nível de validação:** 0 - O protótipo encontra-se totalmente funcional, realizando o fluxo completo de preenchimento, cálculo/processamento e gravação estruturada dos dados no banco de dados.\
**Testes realizados:** O protótipo funcional do aplicativo em andamento foi apresentado à idealizadora, obtendo avaliação positiva quanto à interface, usabilidade e aderência aos objetivos propostos.\
**Aviso de Uso Clínico:** Esta versão destina-se apenas à demonstração técnica e simulação de ambiente. O protótipo ainda não está liberado para aplicação direta com pacientes/usuários finais.\
**O código-fonte e os arquivos da aplicação encontram-se disponibilizados neste repositório no estágio atual de desenvolvimento para fins de registro, transparência.**\
**Mês / Ano de desenvolvimento:** 05/2026 à 09/2026

**Notificação e Relatório Automatizado:** Ao acionar o comando de gravação, o sistema envia automaticamente uma cópia estruturada das respostas ao profissional de saúde responsável pela avaliação psicológica do paciente. O relatório discrimina cada questão, sua respectiva pontuação individual e o escore total obtido, permitindo identificar rapidamente os itens de maior impacto e subsidiar a definição de estratégias terapêuticas personalizadas.

**Abaixo, exemplo do e-mail gerado ao profissional de saúde:**
<details>
<summary><strong>📋 Clique aqui para visualizar a estrutura completa do e-mail </strong></summary>

**Título do e-mail:**  Autoavaliação de Ansiedade em Hemodiálise\
(Abaixo, corpo do e-mail)

Olá, segue Avaliação Final do Paciente: Nome do Paciente

1. Sente-se angustiado(a) ou mal-humorado(a)? = 2
2. Redução da interação social (falta de vontade de se comunicar com outras pessoas? = 1
3. Perda de interesse do autocuidado (perda de interesse em se vestir, em se arrumar)? = 1
4. Falta de motivação para fazer as coisas no dia a dia? = 2
5. Sente-se culpado(a) ou com sentimento de culpa? = 3
6. Sente-se um peso na situação econômica (financeira) da família? = 1
7. Sente-se um peso na situação psicológica (emocional) da família? = 2
8. Sente-se desvalorizado(a) ou fracassado(a)? = 3
9. Tem pensamentos constantes de morte, incluindo ideias de suicídio? = 1
10. Sente-se incapaz de realizar qualquer coisa? = 0
11. Sente-se pessimista ou decepcionado(a)? = 3
12. Sente que precisa se esforçar muito para se concentrar em algo? = 2
13. Sente perda de interesse em atividades que antes gostava? = 3
14. Sente-se sozinho(a)? = 2
15. Chora facilmente? = 3
16. Tem se movimentado mais devagar e demorado a responder? = 2
17. Tem perda de memória (dificuldade em se lembrar de algo)? = 3
18. Sente-se indigno (merecedor) para receber cuidados dos outros? = 3
   
Pontuação Total: 37

</details>

**Abaixo, estrutura do banco de dados sharepoints denominado: HemoAvaliacaoAnsiedade**
<details>
<summary><strong>📋 Clique aqui para visualizar a estrutura completa de campos do SharePoint (47 colunas)</strong></summary>


 
| Nome do Campo | Tipo do Campo | Obrigatória | Descrição Funcional |
| :--- | :--- | :--- | :--- |
| **ID** | Contador | Não (Auto) | Identificador único numérico gerado automaticamente pelo SharePoint. |
| **Titulo** (`Title`) | Texto | Sim | Identifica o nome do instrumento de avaliação (Chave Primária). |
| **ChavePaciente** | Texto | Não | Armazena a chave única composta pelo nome completo do paciente e data de nascimento. |
| **NomePaciente** | Texto | Sim | Armazena o nome completo do paciente. |
| **DataNascimento** | Data e Hora | Sim | Armazena a data de nascimento do paciente. |
| **Sexo** | Texto | Não* | Armazena o sexo biológico do paciente. |
| **DataAvaliacao** | Data e Hora | Sim | Armazena a data da avaliação. |
| **Pergunta1** | Texto | Sim | Armazena a descrição da Pergunta 1. |
| **ValorP1** (`Resposta1`) | Número | Sim | Armazena a pontuação da Pergunta 1. |
| **Pergunta2** | Texto | Sim | Armazena a descrição da Pergunta 2. |
| **ValorP2** (`Resposta2`) | Número | Sim | Armazena a pontuação da Pergunta 2. |
| **Pergunta3** | Texto | Sim | Armazena a descrição da Pergunta 3. |
| **ValorP3** (`Resposta3`) | Número | Sim | Armazena a pontuação da Pergunta 3. |
| **Pergunta4** | Texto | Sim | Armazena a descrição da Pergunta 4. |
| **ValorP4** (`Resposta4`) | Número | Sim | Armazena a pontuação da Pergunta 4. |
| **Pergunta5** | Texto | Sim | Armazena a descrição da Pergunta 5. |
| **ValorP5** (`Resposta5`) | Número | Sim | Armazena a pontuação da Pergunta 5. |
| **Pergunta6** | Texto | Sim | Armazena a descrição da Pergunta 6. |
| **Resposta6** | Número | Sim | Armazena a pontuação da Pergunta 6. |
| **Pergunta7** | Texto | Sim | Armazena a descrição da Pergunta 7. |
| **Resposta7** | Texto | Sim | Armazena a pontuação da Pergunta 7. |
| **Pergunta8** | Texto | Sim | Armazena a descrição da Pergunta 8. |
| **Resposta8** | Número | Sim | Armazena a pontuação da Pergunta 8. |
| **Pergunta9** | Texto | Sim | Armazena a descrição da Pergunta 9. |
| **Resposta9** | Número | Sim | Armazena a pontuação da Pergunta 9. |
| **Pergunta10** | Texto | Sim | Armazena a descrição da Pergunta 10. |
| **Resposta10** | Número | Sim | Armazena a pontuação da Pergunta 10. |
| **Pergunta11** | Texto | Sim | Armazena a descrição da Pergunta 11. |
| **Resposta11** | Número | Sim | Armazena a pontuação da Pergunta 11. |
| **Pergunta12** | Texto | Sim | Armazena a descrição da Pergunta 12. |
| **Resposta12** | Número | Sim | Armazena a pontuação da Pergunta 12. |
| **Pergunta13** | Texto | Sim | Armazena a descrição da Pergunta 13. |
| **Resposta13** | Número | Sim | Armazena a pontuação da Pergunta 13. |
| **Pergunta14** | Texto | Sim | Armazena a descrição da Pergunta 14. |
| **Resposta14** | Número | Sim | Armazena a pontuação da Pergunta 14. |
| **Pergunta15** | Texto | Sim | Armazena a descrição da Pergunta 15. |
| **Resposta15** | Número | Sim | Armazena a pontuação da Pergunta 15. |
| **Pergunta16** | Texto | Sim | Armazena a descrição da Pergunta 16. |
| **Resposta16** | Número | Sim | Armazena a pontuação da Pergunta 16. |
| **Pergunta17** | Texto | Sim | Armazena a descrição da Pergunta 17. |
| **Resposta17** | Número | Sim | Armazena a pontuação da Pergunta 17. |
| **Pergunta18** | Texto | Sim | Armazena a descrição da Pergunta 18. |
| **Resposta18** | Número | Sim | Armazena a pontuação da Pergunta 18. |
| **HoraAvaliacaoI** | Data e Hora | Não | Armazena a hora inicial da avaliação. |
| **HoraAvaliacaoF** | Data e Hora | Não | Armazena a hora final da avaliação (padrão: `[hoje]`). |
| **PontuacaoTotal** | Texto | Sim | Armazena o escore total da avaliação. |
| **Modificado** (`Modified`) | Data e Hora | Não | Metadado nativo do SharePoint com a data/hora da última alteração do registro. |
| **Criado** (`Created`) | Data e Hora | Não | Metadado nativo do SharePoint com a data/hora de criação do registro. |
| **Criado por** (`Author`) | Pessoa ou Grupo | Não | Metadado nativo do SharePoint com o usuário que criou o registro. |
| **Modificado por** (`Editor`) | Pessoa ou Grupo | Não | Metadado nativo do SharePoint com o usuário que realizou a última edição. |



**Nota**: As colunas Modificado, Criado, Criado por e Modificado por são campos padrão gerados automaticamente pelo sistema do SharePoint.
</details>



