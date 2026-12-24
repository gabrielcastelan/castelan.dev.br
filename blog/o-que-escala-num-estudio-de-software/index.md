# O que escala num estúdio de software

> Em setembro de 2025 eu comecei duas coisas no mesmo mês: um estúdio que vende software sob encomenda e a liderança técnica de um produto. Quatorze meses depois, a frase "serviço não escala" não sobreviveu.

Gabriel Castelan · 23 de novembro de 2026 · 5 min de leitura
Assuntos: Synapse, Arquitetura, Negócio
Original: https://castelan.dev.br/blog/o-que-escala-num-estudio-de-software/

"Serviço não escala" é uma das frases mais repetidas em conversa de startup, e quase sempre quem diz ela está comparando dois negócios diferentes: o que cobra por hora e o que cobra por assinatura. Eu faço os dois ao mesmo tempo. Na Synapse eu vendo projeto sob encomenda. Na Easy Alert eu lidero o time de um produto que síndico, construtora e prestador usam todo dia. Convivendo com os dois, o que eu concluí não é que a frase está certa ou errada. É que ela mede a coisa errada.

## O que sobra depois da entrega

A conta óbvia de um estúdio é hora vendida contra hora trabalhada. Quem olha só para ela chega rápido no teto: para faturar mais, contrate mais gente. É verdade, e é por isso que consultoria tem margem apertada e cresce reto, nunca em curva.

O que muda a conta é o que sobra depois que o projeto é entregue. No nosso caso, sobra um template de API. Ele não tem nenhuma regra de negócio dentro: tem autenticação com JWT, registro, refresh token, recuperação de senha, controle de acesso por papel e permissão, log estruturado, métrica, dashboard, documentação da API e armazenamento de arquivo. É tudo aquilo que nenhum cliente quer pagar para discutir e que todo projeto precisa ter.

Começar um projeto novo, hoje, é isto:

```
docker compose up -d      # Postgres, Redis, MinIO, Loki, Prometheus, Grafana
npm install
npm run migration:run
npm run seed:run
npm run dev
```

Nada nessa lista é decisão de negócio. É exatamente o conjunto de decisões que eu não quero tomar de novo, e cada uma delas já passou por produção no projeto anterior. O que eu entrego a cada cliente é cada vez menos código novo e cada vez mais escolha já testada.

## A alavanca não tem lado bom

Essa parte costuma ficar de fora quando se fala de reaproveitamento. Alavanca multiplica nos dois sentidos.

Quando o erro está no template, ele não fica num projeto. Ele chega em todos os serviços que nasceram dele, de uma vez, incluindo os que já estão em produção em clientes diferentes. A plataforma que eu lidero na Easy Alert é um exemplo: os serviços dela saíram da mesma base. Uma decisão ruim ali não é um bug de um sistema, é um bug de uma frota.

> Nota de margem: isso é parecido com o risco de depender de uma biblioteca de terceiro. A diferença é que o template é escolha minha, e o responsável por ele sou eu.

Na prática, isso mudou o que revisão de código significa para mim. Revisar uma mudança no projeto de um cliente é opinião sobre aquele projeto. Revisar uma mudança no template é decisão sobre todos os próximos, tomada antes de saber quais vão ser. São duas atividades com o mesmo nome e com peso completamente diferente, e eu demorei para tratar a segunda como ela merece.

## Então o que é escalabilidade numa startup?

A definição que sobrou para mim é chata e funciona: escalar é fazer a próxima entrega custar menos que a anterior.

Num produto, a próxima entrega é o próximo usuário, e o custo cai porque o software já está escrito. Num estúdio, a próxima entrega é o próximo cliente, e o custo cai porque parte do software já está escrita. É o mesmo mecanismo operando em escalas diferentes, e os dois concentram risco no mesmo ponto: naquilo que todos os clientes passaram a compartilhar.

Quem contrata mais gente para faturar mais não está escalando, está crescendo. As duas coisas são boas e não são a mesma coisa. A pergunta que separa uma da outra não é qual é o modelo de receita, é quanto do último projeto você conseguiu não escrever de novo.

É essa que eu tento responder com número a cada entrega.
