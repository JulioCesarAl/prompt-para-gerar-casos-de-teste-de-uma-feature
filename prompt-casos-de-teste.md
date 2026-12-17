# Desafio Criativo DIO — Prompt para geração de casos de teste

Atue como analista de qualidade de software (QA) e gere casos de teste funcionais para a seguinte funcionalidade fictícia.

## Funcionalidade e contexto

- **Funcionalidade:** criação de tarefas em um projeto.
- **Produto:** plataforma de gestão de projetos que permite organizar as tarefas de uma equipe.
- **Quem executa a ação:** gerente de projeto autenticado, com permissão para criar tarefas no projeto selecionado. O membro comum pode visualizar a lista, mas não criar tarefas.

## Caminho principal

1. O gerente acessa a lista de tarefas do projeto e seleciona o botão "Nova tarefa".
2. O sistema apresenta o formulário com os campos "Título" e "Descrição".
3. O gerente informa um título válido, preenche a descrição, se desejar, e seleciona "Salvar".
4. O sistema registra a tarefa, retorna à lista, exibe a nova tarefa e apresenta a mensagem "Tarefa criada com sucesso.".

## Regras de negócio

- O campo Título é obrigatório. Quando vazio, o sistema mantém o formulário aberto e exibe "Informe o título.".
- O título deve ter entre 3 e 80 caracteres, inclusive. Fora dessa faixa, o sistema mantém o formulário aberto e exibe "O título deve ter entre 3 e 80 caracteres.". Para título vazio, prevalece a validação de obrigatoriedade.
- A descrição é opcional.
- Cada projeto pode conter no máximo 10 tarefas. Ao tentar salvar a décima primeira, o sistema mantém o formulário aberto e exibe "Limite de 10 tarefas por projeto atingido.". O botão "Nova tarefa" permanece disponível ao gerente mesmo quando o limite foi atingido.
- Apenas gerentes do projeto podem criar tarefas. Para membros comuns, a lista permanece visível, mas o botão "Nova tarefa" não é apresentado e a criação não é permitida.
- Em qualquer tentativa rejeitada, nenhuma nova tarefa é registrada.

## Cobertura obrigatória

- Caminho feliz: criar uma tarefa com título e descrição válidos.
- Caminho alternativo: criar uma tarefa sem descrição.
- Erro e validação: cobrir título vazio, título fora da faixa permitida, limite de tarefas excedido e ausência de permissão.
- Borda: testar títulos de 2, 3, 80 e 81 caracteres; testar a criação da décima e da décima primeira tarefa.
- Um caso de borda que também viole uma regra deve ser classificado como "Borda / Erro", sem criar duplicatas.

## Formato da resposta

Gere exatamente 10 casos de teste independentes em uma tabela Markdown com as colunas:

ID | Título | Tipo | Pré-condição | Passos | Resultado esperado

Use IDs sequenciais (CT-001 a CT-010), dados concretos, passos numerados e resultados verificáveis. Para títulos longos, especifique a letra A repetida exatamente 80 ou 81 vezes. Para testes de limite, informe a quantidade de tarefas existentes antes e depois da tentativa. Mantenha válidas as demais condições ao testar uma regra isolada.

## Restrições

- Não invente campos, botões, telas ou mensagens.
- Não repita o mesmo caso com outro título.
- Não escreva resultados vagos: indique a mensagem, o estado da interface e se a tarefa foi ou não registrada, conforme a descrição.
- Antes da tabela, liste os pontos ambíguos que possam afetar a execução dos testes. Não transforme comportamentos não especificados em requisitos.
