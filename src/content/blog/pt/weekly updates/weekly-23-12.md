---
title: "Weekly #02 — 23/12"
pubDate: 2026-12-23T23:11:00-03:00
# updatedDate: 2026-12-13T00:00:00-03:00
category: "weekly-updates"
description: "Formatura, celular voltando e morrendo de novo"
tldr: "tava indo bem até tudo dar errado"
draft: true
tags: ["formatura", "despedidas", "email"]
series: "Notas Semanais"
seriesOrder: 2
featured: true
mood: "estressado + triste + alguma coisa n sei"
listeningTo: "A Escrava Isaura - Lupe de Lupe"
externalLinks:
  - label: "Nowboxd"
    url: "https://github.com/bagi-sh/nowboxd"
  - label: "Artigo da 404media"
    url: "https://www.404media.co/manifestos-fear-and-loser-thinking-inside-protons-ai-reckoning/"
  - label: "Post do Now Listening"
    url: "https://bagi.dev.br/en/blog/general/now-listening/"
---

e aí, sou eu de novo, espero que vc esteja bem pq eu n tô. esse post tá atrasado, inclusive, pq eu tava esperando pra postar depois da minha formatura, que foi ontem.

talvez vc esteja perguntando agora "como vc tá se sentindo?", "triste por ter acabado a escola?", "feliz por agora ser adulto?" ou qualquer coisa assim (ou talvez não, vc pode nem ligar pra isso), mas na vdd eu não consigo responder nenhuma dessas perguntas.

vamos começar do começo. primeiro de tudo, só 1 ou 2 dias depois do último semanal, meu celular voltou, e aí eu finalmente comprei o domínio onde o site tá agora (`bagi.dev.br`, que aliás eu acho um nome bem daora) e, se vc tá se perguntando isso, sim, eu _tive_ o dinheiro pra consertar meu celular.

## Serviços de email

enfim, depois de comprar o domínio, eu pensei que agora queria ter um email com ele (tipo aqueles emails curtos e corporativos, ex.: `contact@bagi.dev.br`), mas como alguém que cresceu na internet, eu tenho vários emails (e n tenho orgulho disso) e tava precisando organizar tudo de verdade. como dá pra ver no meu site, agora eu tô usando o proton como email principal, mas eu ainda tenho pelo menos mais uns quatro gmails. organizar tudo vai dar uma bagunça, e eu tenho muita preguiça

mas como eu já uso um gerenciador de senhas, achei que n ia demorar tanto nem ia ser difícil, mas eu acabei n fazendo mesmo assim pq meu celular morreu de novo (já chego lá)

e aliás, vcs estão vendo o que tá rolando com o proton (o email, n o proton da valve) esses tempos? o CEO deles, Andy Yen, tá ficando doido igual qualquer outro CEO de empresa de tech. aquele artigo da 404media sobre ele tá me fazendo confiar menos nos serviços deles, mas também me fez perceber que literalmente todos os serviços de email são uma merda. Enfim, parece que o Andy Yen ta sendo bem incisivo com seus funcionarios sobre usar IA, ignorando até testes na criptografia (que é um dos unicos diferenciais deles, mas até nisso o tuta ta na frente)

eu tava tentando procurar alguma outra opção além do proton mail pra usar, pensei no tuta mail, mailbox.org e etc. e mano, pq o proton é o único que tem preço em real? tipo, meu objetivo principal é n usar um serviço de email de big tech e ter meu próprio domínio no email, mas isso tá ficando difícil, talvez eu tenha que continuar usando o proton mesmo com essas red flags. talvez eu faça outro post sobre essa situação também

## Nowboxd

lembra quando eu fiz o post sobre o [problema do Now Listening?](https://bagi.dev.br/en/blog/general/now-listening/) <- (texto clicável aliás, mas tá branco n sei pq) então, finalmente tá funcionando a primeira versão, e eu chamei de nowboxd, pq ele envia os dados de now listening do rockbox e é um daemon (nome bem criativo, inclusive). a estratégia de file descriptor que eu tinha descrito no outro post n funcionou completamente inclusive, pq o rockbox guarda tipo uns 4 deles, pras próximas faixas também, e n dá pra saber qual tá tocando agora só lendo `/proc/{pid}/fd`, então eu precisei usar um esquema com dumpsys pra ler as notificações e aí, pela notificação, ele sabe qual fd abrir e ler o resto dos metadados. é daora, posso até fazer um post sobre isso também, mas eu ainda tô devendo alguns outros posts pra vcs então ta me dando preguiça (preciso de uma to do list pra esse ngc)

esse projeto ficou legal demais, pq eu to realmente usando (e sendo o único btw) e agora o widget de now listening no header do site vai ficar bem mais ativo. E falando em atividades, agora a do discord pode voltar quando eu tiver usando o player, igual a do spotify mas tipo por enquanto ainda n tá, pq o plugin de status de música do vencord baseado no listenbrainz é bem meia boca, fica bugando. pra minha sorte, eu já tenho um projeto sobre atividades do discord que talvez eu use pra fazer o meu próprio (aliás, discord phoenix parece estar muito daora)

e só agora eu percebi pq o listenbrainz n tá calculando minhas estatisticas, na verdade n tá calculando o de ninguém. parece que eles tão passando por um aperto fazendo um refactor gigante pq o número de usuários cresceu muito rápido. espero que eles estejam bem, eu meio que imagino pelo que eles estão passando lendo os detalhes do post deles, n vou mais reclamar sobre eles

## Formatura

eu tava fazendo um post só sobre a minha formatura, a festa e os últimos 3 anos, mas vai demorar um pouco pra ficar pronto, tenho muita coisa pra falar. mas a formatura em si foi bem divertida. foi simples, tipo, só coloquei um terno maneiro, peguei meu diploma, apertei a mão de alguns professores (quase todos) e conversei com o pessoal que tava lá. também fiz as unhas combinando com a minha gravata (vermelho vinho era a cor/tema da festa).

n tenho muito o que falar da festa em si sem puxar assunto do passado, então vou deixar isso pra outro post, mas eu também n sei como me sentir — tô meio nostálgico, preocupado e todas essas coisas que vc sente quando é adolescente e acabou de terminar a escola. vou tentar n pensar só nas coisas ruins pelo menos.

e mano, ontem, logo depois da festa, quando cheguei em casa, tentei carregar meu celular e ele simplesmente n funcionou... agora tô sem ele de novo. eu juro que ele tava funcionando ontem de manhã mesmo :(

agora, por causa dos feriados de natal e ano novo, provavelmente eu só vou conseguir consertar em janeiro, o que é bem triste.

enfim, acho que é isso por essa semana, até logo, tchau
