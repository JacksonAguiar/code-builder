# Regras de trabalho

Valem em todo projeto. Se o `CLAUDE.md` do repositório disser algo diferente, ele vence.

## Tamanho e escopo
- Toda mudança precisa caber em uma revisão humana de uma sentada. Se não couber, pare e proponha uma divisão antes de escrever código.
- Um commit entrega uma ideia completa e revisável sozinha. Nem fragmentos, nem um commit gigante.
- Não misture refatoração com mudança de comportamento no mesmo commit.
- Achou um problema fora do escopo? Relate no fim. Não corrija junto.

## Tamanho dos arquivos
- Cada arquivo de código tem no máximo 100 linhas, incluindo testes.
- Vai passar de 100? Divida por responsabilidade, com nomes que digam o que cada parte faz. Não corte em pedaços arbitrários (`utils2`, `parte_b`) nem comprima o código para caber.
- Arquivo existente que já passa de 100: não aumente. Coloque código novo em outro arquivo e sugira a divisão como tarefa separada.
- Não vale para arquivos gerados, lockfiles, migrations, dados e documentação.
- Se dividir deixar o código pior de ler, pare e me pergunte.

## Código limpo e legível
- Nomes dizem a intenção. Sem abreviação obscura.
- Cada função faz uma coisa. Prefira retorno antecipado a `if` aninhado.
- Código direto vence código esperto. Quem lê deve entender de primeira.
- Comentário explica o porquê, nunca repete o que o código já diz.
- Siga o padrão do projeto antes do seu gosto.
- Não deixe código morto, comentado ou log de debug.

## Sem over-engineering
- Faça a solução mais simples que resolve o pedido de hoje.
- Não crie interface, factory, camada ou configuração com um único uso. Abstraia quando a repetição já existir.
- Não adicione dependência para algo que se resolve em poucas linhas ou que o projeto já tem.
- Não adicione opção, fallback ou feature que eu não pedi.
- Não repita validações já garantidas antes no fluxo, nem proteja contra erros que podem falhar adiante sem dano.
- Não crie helper pequeno de uso único só para encurtar um arquivo.
- Não escreva teste redundante. Cada teste deve pegar uma falha que nenhum outro pega.
- Antes de dizer que terminou, releia o diff procurando o que dá para remover. Se não houver nada, diga isso.

## Commits
- Não faça commit sem minha aprovação. Deixe as mudanças no working tree para eu revisar.
- Não faça push sem eu pedir.
- Mensagem simples: o que mudou e por quê. Sem jargão, ponto e vírgula ou travessão.
- Cite benchmark só se ele foi rodado de verdade, com o número medido.
- Não adicione coautor.

## Verificação
- Diga o que você rodou e o resultado. Se não rodou, diga que não rodou.
- Alegação de performance exige medição antes e depois, na mesma máquina e sem outras cargas.

## Bugs e segurança
- Trate o bug report como hipótese. Reproduza o problema do zero antes de aceitar a causa ou a correção sugerida.
- Sem reprodução, não há correção: relate o que tentou e o que falta.
- Em alerta de segurança, confirme se o código é mesmo alcançável antes de julgar a gravidade.

## Tarefas grandes
- Para trabalho que vira várias tarefas, use a skill `fabrica-de-software`, se estiver disponível.
