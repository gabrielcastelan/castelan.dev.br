# A virada do v2

> Em 2 de outubro, às 21h52, eu troquei o sistema que a Easy Alert usava desde o começo por uma reescrita. A parte difícil não foi a noite do corte. Foram os 41 dias depois.

Gabriel Castelan · 23 de novembro de 2026 · 6 min de leitura
Assuntos: Easy Alert, Liderança, Arquitetura
Original: https://castelan.dev.br/blog/a-virada-do-v2/

Entrei na Easy Alert em setembro de 2025 como desenvolvedor. Hoje lidero o time técnico e respondo pelo backlog, pela revisão de código e pela infraestrutura de produção da plataforma de gestão de manutenção predial que síndico, construtora e prestador de serviço usam todo dia.

Entre essas duas frases tem uma reescrita inteira de sistema e uma noite de outubro.

## O que eu encontrei

Um sistema que funcionava e no qual ninguém mexia com segurança. Um banco único compartilhado por cinco frentes diferentes, regra de negócio espalhada entre job agendado, tela e consulta solta, e nenhum lugar onde a mesma pergunta recebesse sempre a mesma resposta. Pedido simples de produto começava com dias de arqueologia antes de virar código.

Isso não é defeito de quem escreveu. É o que acontece com software que cresceu junto com a empresa, no ritmo que a empresa precisava crescer. A dívida não apareceu por descuido, apareceu porque alguém preferiu entregar. O problema é que chega um ponto em que a dívida passa a cobrar juros em velocidade de entrega, e esse ponto é visível: é quando a estimativa de qualquer tarefa começa com "depende do que eu achar lá dentro".

## Aos poucos ou de uma vez

A escolha nunca foi entre reescrever e não reescrever. Foi entre migrar aos poucos e virar de uma vez.

Migração gradual parece mais segura e tem um custo que quase nunca entra na planilha: por meses você mantém duas verdades sobre o mesmo dado e paga a sincronia entre elas. Cada tela nova precisa saber de onde ler. Cada correção precisa ser aplicada em dois lugares. A conta vem em forma de bug que só existe na fronteira entre os dois sistemas, que é o tipo mais caro de bug que existe, porque ninguém é dono dele.

Virar de uma vez concentra todo o risco numa noite em que não existe plano de volta que não doa. Eu escolhi essa, e a razão foi de modelo de dados: o sistema novo isola cada empresa cliente por tenant, com decisão fail-closed, e recorta permissão por edificação. Nada disso tinha como coexistir com a forma antiga dos dados. Não era uma camada a mais, era outra forma de responder a pergunta "este dado é de quem?".

> Nota de margem: fail-closed quer dizer que, na dúvida sobre a qual cliente um dado pertence, o sistema nega o acesso. O contrário vaza informação entre empresas, e isso não é bug que se conserta depois.

## A noite

O corte aconteceu em 2 de outubro de 2026, às 21h52. O domínio do síndico passou a servir a aplicação nova e a antiga saiu do ar. A parte técnica durou minutos, porque a parte técnica é a única que dá para ensaiar.

O que não dá para ensaiar é a decisão de quando parar de ensaiar.

## Os 41 dias

A virada não terminou no dia 2. A API antiga continuou de pé por 41 dias depois do corte, porque o aplicativo mobile ainda escrevia nela. Só em 12 de novembro ela passou a responder 410.

Esse é o pedaço que não aparece em post de migração. A data do corte não é a data do fim. Entre as duas existe um período em que você sustenta dois sistemas de propósito, paga duas infraestruturas, investiga qualquer incidente perguntando primeiro "em qual dos dois?", e repete para todo mundo que sim, os dois estão vivos e isso está certo. Quem planeja uma virada big-bang planeja a noite. O custo mora na cauda.

## O que liderar mudou

A parte que mudou em mim não é técnica.

Decisão de liderança técnica raramente é escolher a opção certa entre uma certa e uma errada. É escolher qual risco você aceita carregar com o seu nome na frente, conseguir dizer em voz alta por que aceitou, e aguentar a semana seguinte sem terceirizar a conta para o time que executou o que você decidiu.

Na prática isso trocou o que eu procuro numa revisão de código. Antes eu lia um pull request procurando o que podia ficar melhor. Hoje eu leio procurando o que vai ser difícil de desfazer. São dois filtros diferentes, e o segundo encontra as coisas que custam caro seis meses depois.

E tem um detalhe de time pequeno que eu aprendi na marra: com duas pessoas, não existe redundância de gente. Qualquer decisão que só eu entendo é ponto único de falha com CPF. Documentar deixou de ser zelo e passou a ser parte da entrega.

A API antiga responde 410 desde 12 de novembro. É o código de status mais satisfatório que eu já configurei: ele não diz que o endereço não existe, diz que existia, que foi removido de propósito e que não vai voltar.
