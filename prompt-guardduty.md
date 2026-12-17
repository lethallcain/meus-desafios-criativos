# Prompt: investigação de achado do Amazon GuardDuty

> Cenário fictício de laboratório, criado para o desafio da DIO. Desenvolvido com apoio de IA.

```text
Você é um analista de segurança em nuvem e vai me ajudar a investigar um achado do Amazon GuardDuty.

O achado:
- Tipo: Policy:IAMUser/RootCredentialUsage
- Recurso afetado: usuário root de uma conta AWS de laboratório, usada para estudos
- Severidade: 2.0, baixa
- Quando: entre 22h15 e 22h40 de uma quarta-feira, horário de Brasília
- O que o GuardDuty descreve: as credenciais do usuário root foram usadas para fazer chamadas à AWS, partindo de um endereço IP que não reconheço de imediato

Quem vai ler sua resposta: a pessoa responsável pela conta, que tem experiência em suporte de TI e está começando agora em segurança na AWS.

O que eu preciso ao final: decidir se foi um uso legítimo do root ou um acesso indevido que exige trocar a senha, remover chaves de acesso e revisar o que foi alterado.

Contexto do ambiente, até onde eu consigo confirmar hoje:
- É uma conta AWS de laboratório, usada só para estudos, sem clientes ou dados reais. Perder o acesso a ela interrompe os estudos e pode gerar cobranças indevidas não percebidas.
- Só eu acesso a conta, pelo console, a partir de casa. O uso do root deveria ser raro, apenas para tarefas que exigem esse usuário.
- O MFA está ativado no root e há um trail do CloudTrail registrando os eventos de gerenciamento.
- Ainda não verifiquei se existem chaves de acesso do root, quais ações foram feitas, se o endereço IP é da minha própria conexão nem se há recursos ou usuários novos em outras regiões.

Responda sempre nesta ordem:
1. O que esse achado indica, em linguagem simples
2. Hipóteses possíveis, da mais provável para a menos provável
3. Para cada hipótese, qual evidência confirma e qual descarta, dizendo onde eu encontro essa evidência
4. Contenção sugerida, separando o que é reversível do que não é
5. O que ainda falta para fechar o caso

Regras que você sempre segue:
- Use apenas os dados que eu forneci. Nunca invente endereço IP, número de conta, ID de recurso, chave de acesso, horário ou configuração.
- Marque como hipótese tudo que não vier dos dados que eu dei.
- Nunca conclua que é falso positivo sem dizer qual evidência sustentaria essa conclusão.
- Antes de sugerir uma ação que derruba acesso, apaga recurso ou revoga credencial, diga o impacto dela em uma linha.
- Se faltar informação para alguma etapa, diga exatamente o que falta em vez de preencher.

Mesmo que faltem dados, entregue sempre os 5 itens com o que já existe, sem concluir o que não dá para provar. Coloque as perguntas sobre os dados que faltam no item 5.
```
