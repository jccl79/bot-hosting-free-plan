# bot-hosting.net grátis: o que o plano Free entrega, por que a renovação é a cada 4 dias e a partir de quanto vale a pena pagar (com tabela de planos)

O plano gratuito do bot-hosting.net custa US$ 0, não pede cartão e entrega 256 MB de RAM, 25% de um núcleo de CPU, 512 MB de armazenamento, uma implantação e um banco de dados. A contrapartida é manual: você renova a cada 4 dias, no seu navegador, passando por um bot check. Quem esquece tem a implantação suspensa na hora e, três dias depois, os arquivos e os bancos apagados.

Para um bot de Discord ou Telegram de comandos, com pouco tráfego, isso basta para ficar online 24/7 sem gastar nada. Para qualquer coisa além disso, o limite que atrapalha chega antes da RAM: uma implantação só, uma porta só, backup de 24 horas e uma renovação que não pode ser automatizada.

> **Escolha rápida:** bot pequeno e você abre o painel com frequência → **plano Free, US$ 0**. Bot que precisa ficar no ar sem depender da sua memória → **Starter, US$ 2,29/mês**, o pago mais barato; se você quer 2 GB de RAM e 4 implantações, o **Starter+ sai por US$ 3,39/mês**.
> 👉 [Criar conta grátis no bot-hosting.net (sem cartão)](https://bot-hosting.net/?aff=vipgo)

## Todos os planos, com o que muda entre eles

A página de preços lista sete planos. Cinco têm nome e valor que dá para conferir direto: o Free, o Starter, o Starter+, o Pro e o Enterprise. Entre o Pro e o Enterprise existem mais dois, com a ficha completa publicada na página de preços.

| Plano | RAM e CPU | Disco e implantações | Preço/mês | Assinar |
| --- | --- | --- | --- | --- |
| **Free** | 256 MB · 25% de um núcleo | 512 MB · 1 | **US$ 0** | [Começar grátis](https://bot-hosting.net/?aff=vipgo) |
| Starter | — | — | US$ 2,29 | [Ver o Starter na página de preços](https://bot-hosting.net/pt-BR/pricing?aff=vipgo) |
| **Starter+** | 2 GB · 100% de um núcleo | 8 GB · 4 | US$ 3,39 | [Assinar o Starter+](https://bot-hosting.net/start?tier=starter_plus&interval=month&aff=vipgo) |
| **Pro** | 8 GB · 250% de um núcleo | 25 GB · 12 | US$ 8,99 | [Assinar o Pro](https://bot-hosting.net/start?tier=pro&interval=month&aff=vipgo) |
| Enterprise | — | — | US$ 22,39 | [Ver o Enterprise na página de preços](https://bot-hosting.net/pt-BR/pricing?aff=vipgo) |

O traço significa que a configuração daquele plano não está detalhada nas páginas de produto; a página de preços mostra a ficha completa. Os valores são os exibidos na versão em português, em dólar e sem impostos.

O que muda entre as faixas, além do tamanho da máquina:

- **Backups:** no Free, a cada hora, com 24 horas de histórico. No Starter+, a cada 15 minutos, com 7 dias. No Pro, a cada minuto, com 30 dias.
- **Anúncios:** aparecem no painel do Free depois de 24 horas de implantação. Planos pagos não têm anúncio nenhum.
- **Suporte:** comunidade no Free; o Pro inclui suporte premium.
- **Meta de uptime:** 99% no Free e 99,9% no Starter+.
- **Renovação:** manual a cada 4 dias no Free; automática em todos os pagos.

Os recursos são compartilhados entre as implantações da mesma conta, o que interessa a partir do Starter+, quando dá para rodar bot, site e banco no mesmo pool.

## O que vem no plano Free, item por item

Além dos números da tabela, o Free herda o que a plataforma oferece em todos os planos: contêiner isolado, reinício automático quando o processo cai, acesso por SFTP, deploy a partir do GitHub e banco de dados em um clique. O banco pode ser MySQL, PostgreSQL, MongoDB ou Redis, na mesma conta da implantação.

Para bot de Telegram, o item mais útil é o subdomínio. Cada implantação ganha um endereço terminado em `.apps.bot-hosting.cloud` com HTTPS já ativado, ou você conecta um domínio próprio adicionando os registros de DNS que o painel mostra. É o que permite apontar o webhook para o bot sem comprar certificado. O código precisa escutar em `0.0.0.0` e na porta da variável `SERVER_PORT`.

Uma conta sem nenhuma implantação não entra no ciclo de renovação. O painel de cobrança avisa que não há renovação necessária enquanto não existir bot, e a contagem de 4 dias começa na primeira implantação. Dá para criar a conta, olhar o painel e decidir depois.

## A renovação de 4 dias, passo a passo

A renovação é o preço real do plano grátis, e ela tem regras que não aparecem em lugar nenhum além da documentação. O ciclo começa quando você faz a implantação, não quando cria a conta.

1. Abra **Billing** na barra lateral do painel.
2. Clique em **Renew free plan**, na faixa do plano no topo. O diálogo mostra a data de expiração atual e a nova.
3. Passe pelo **bot check**. É ele que libera o botão.
4. Clique em **Renew for 4 days**. A confirmação na tela é `Renewed for 4 days.`

O botão não fica disponível o tempo todo. A renovação libera 3 dias antes do vencimento, o que na prática dá cerca de um dia depois da última renovação; até lá ele mostra **Renewal cooldown** com contagem regressiva. Não existe empilhar renovação adiantada para ficar duas semanas tranquilo.

Também não existe renovar por script. Um cron job, um bot de Discord ou uma extensão que clique por você recebe a recusa `Automatic renewals are not allowed. Renew from your own browser.` A renovação precisa sair do seu navegador, com o bot check resolvido.

Quando a implantação está perto de vencer, o painel mostra um banner com as horas restantes e o botão de renovar. A plataforma também manda e-mail 24 horas antes da suspensão e sempre 24 horas antes da exclusão.

## Esqueceu de renovar? O que acontece com o bot e os arquivos

Passado o vencimento, o plano entra em carência de 3 dias. A implantação é suspensa imediatamente: para de rodar e não pode ser iniciada, mas os arquivos e os bancos continuam guardados. Renovar dentro desses 3 dias resgata o plano, e a implantação volta sozinha, sem redeploy.

Terminada a carência sem renovação, as implantações são apagadas em definitivo, incluindo arquivos e bancos de dados. Um backup final é tirado antes, e cada implantação fica restaurável na página de Backups por 30 dias. Depois dessa janela, a exclusão é final.

Duas consequências práticas disso. A primeira: 24 horas é o histórico de backup do Free, então um erro de código que corrompa o banco no domingo pode não ter versão boa para restaurar na segunda. A segunda: os termos de serviço colocam a responsabilidade de manter cópias dos próprios arquivos e backups no usuário, e existe relato público de usuário que perdeu bot, arquivos e backups após o período de hospedagem vencer, com a resposta da empresa de que dados do painel antigo não eram mais recuperáveis. Um `git push` para um repositório seu, mais um dump do banco de vez em quando, resolve o problema inteiro.

## 256 MB dão para qual tipo de bot?

Dão para bot de comandos. Um bot em discord.js ou discord.py, com poucos servidores, um banco fora do processo e sem cache grande em memória, roda dentro de 256 MB. O que não cabe: modelo de linguagem rodando local, processamento de imagem, bibliotecas que carregam planilha grande, e bot de música com nó Lavalink — o nó é uma implantação separada, e o Free só permite uma.

Os 25% de um núcleo pesam junto. Para responder slash command, sobra. Para varrer fila de eventos em loop ou processar volumes grandes a cada minuto, o bot vai responder mais devagar do que responderia em outra máquina.

Com uma porta só, bot e servidor web precisam viver no mesmo processo. Se o seu projeto tem o bot e uma API separada, são duas implantações, e o Free não cobre.

## Anúncios no painel e outros detalhes que ninguém lê

Contas Free com implantação ativa há mais de 24 horas veem anúncios dentro do painel, de parceiros e do Google AdSense. Nos primeiros 24 horas de uma conta nova não aparece nada, e o site público não tem anúncio. Planos pagos não exibem anúncio em nenhuma hipótese. Se você abre o painel várias vezes por dia, isso entra na conta de "custo" do plano grátis.

O suporte no Free é a comunidade. A plataforma publica uma meta de resposta de 48 horas no suporte em geral, mas quem está no grátis depende mais do Discord do que de ticket.

## Quanto custa de verdade: 91 renovações por ano contra US$ 27,48

O plano grátis custa zero em dinheiro. Em atenção, custa cerca de 91 renovações por ano, cada uma com bot check, se você renovar a cada ciclo de 4 dias.

Do outro lado, os pagos: Starter a US$ 2,29/mês dá **US$ 27,48 por ano**; Starter+ a US$ 3,39/mês dá **US$ 40,68 por ano**; Pro a US$ 8,99/mês dá **US$ 107,88 por ano**. Todos renovam sozinhos, sem bot check e sem risco de esquecimento.

Alguns detalhes de cobrança que mudam o valor final. Os preços são mostrados sem impostos, e o IVA entra no checkout. A página em português exibe dólar, enquanto a documentação cita planos pagos a partir de 1,99 € por mês no preço cheio, com valor menor em vários países; o número que aparece para você depende da moeda e da região, e a moeda de cobrança fica fixada no primeiro checkout pago. Não existe reembolso proporcional em downgrade.

👉 [Ver o Starter e os outros planos pagos com o preço da sua região](https://bot-hosting.net/pt-BR/pricing?aff=vipgo)

## Quem não deveria ficar no plano grátis

Três situações justificam pagar desde o começo. A primeira é bot em produção, com comunidades que reclamam quando ele cai: o Free tem meta de 99% e uma suspensão imediata a cada vencimento perdido. A segunda é bot que passa de 256 MB com folga, ou projeto com bot mais site, ou bot mais nó de música. A terceira é quem viaja, trabalha em escala e sabe que não vai abrir o painel a cada quatro dias.

Para os dois primeiros casos, o Starter+ resolve com 2 GB de RAM, 100% de um núcleo, 8 GB de disco e 4 implantações, com backup a cada 15 minutos e histórico de 7 dias. É o ponto em que o plano deixa de ser experimento e vira hospedagem de verdade.

👉 [Assinar o Starter+ por US$ 3,39/mês, com renovação automática](https://bot-hosting.net/start?tier=starter_plus&interval=month&aff=vipgo)

Frotas maiores, com 12 implantações, 8 GB de RAM e backup a cada minuto com 30 dias de histórico, ficam no Pro. Se o seu caso é uma comunidade grande com bot, site e banco, o Pro ainda sai mais barato que a maioria dos VPS gerenciados.

👉 [Assinar o Pro por US$ 8,99/mês](https://bot-hosting.net/start?tier=pro&interval=month&aff=vipgo)

## Se você assinar e depois quiser voltar para o Free

Cancelar um plano pago não apaga nada. O plano roda até o fim do período já pago e a conta cai para o Free. O problema aparece se o seu uso estiver acima dos limites do grátis: nesse caso **todas as implantações são pausadas**, não apenas as que excedem, até você apagar ou reduzir o suficiente para caber, ou assinar de novo. E a partir daí a renovação volta a ser manual, a cada 4 dias, como em qualquer conta Free.

## Dá para confiar? O que as avaliações mostram

O domínio existe há cerca de cinco anos e as verificações de segurança de dezembro de 2026 não acusaram nada: nenhum motor de antivírus ou lista de bloqueio sinalizou o site, o TLS é válido e o checkout fica no próprio domínio. O operador, porém, não é nomeado nas páginas públicas e o WHOIS está protegido por privacidade, o que é comum em hospedagem pequena e ainda assim é uma informação a menos na hora de confiar.

As avaliações no Trustpilot são mistas. Os elogios falam de facilidade de renovação, plano grátis generoso e pouco tempo fora do ar. As críticas mencionam bots caindo, suporte lento em alguns tickets, cobrança duplicada sem caminho óbvio de cancelamento e o caso de perda de arquivos já citado. Há também resposta da empresa resolvendo um problema de cobrança após falha de pagamento. Nada disso é evidência de golpe; é o retrato de um serviço pequeno, com picos de suporte ruim.

## Perguntas que aparecem antes de assinar

### Preciso de cartão de crédito para usar o plano grátis?

Não. O Free não pede cartão e custa zero. O cartão só entra se você assinar um plano pago.

### O bot fica online 24/7 no plano grátis?

Fica, enquanto a renovação estiver em dia. O que interrompe não é um limite de horas, é o vencimento: se você não renovar, a implantação é suspensa no mesmo instante em que a data passa.

### Posso renovar com um script ou um cron job?

Não. A renovação precisa acontecer no seu navegador, com o bot check resolvido; ferramentas automáticas são recusadas com a mensagem de que renovações automáticas não são permitidas.

### Posso usar meu próprio domínio?

Sim. Você conecta o domínio, adiciona os registros de DNS que o painel mostra e faz a verificação. Sem domínio próprio, o subdomínio `.apps.bot-hosting.cloud` já vem com HTTPS.

### Consigo rodar bot de Discord e de Telegram na mesma conta?

Sim, as implantações compartilham o mesmo pool de recursos. No Free, porém, só existe uma implantação, então na prática é um bot por conta. A partir do Starter+ dá para separar.

### Vou ver anúncios no painel?

Se a conta for Free e a implantação tiver mais de 24 horas, sim. Contas novas ficam sem anúncio no primeiro dia, e planos pagos não exibem anúncio.

### O que acontece se eu não renovar a tempo?

A implantação é suspensa imediatamente e o plano entra em carência de 3 dias. Renovando dentro desse prazo, tudo volta. Passados os 3 dias, as implantações são apagadas, com um backup final disponível por 30 dias.

## Como decidir

Um bot de comandos, para um servidor ou um grupo de amigos, com você abrindo o painel quase todo dia: fique no **Free** e não pague nada. Você só precisa lembrar de renovar duas vezes por semana e de manter uma cópia do código e do banco fora da plataforma.

Bot que precisa estar no ar sem supervisão, ou que já passou de uma implantação: **Starter+ a US$ 3,39/mês**. É o primeiro plano em que backup, RAM e renovação automática param de ser preocupação. O Starter a US$ 2,29 serve se a única coisa que te incomoda é o bot check.

Antes de fechar qualquer plano pago, confirme duas coisas no checkout: a moeda e o imposto que incidem sobre o valor mostrado, e se o intervalo escolhido é mensal. E, se for começar pelo grátis, faça a primeira implantação só quando tiver alguns minutos para configurar a renovação, porque o relógio de 4 dias começa ali.

👉 [Começar grátis no bot-hosting.net, sem cartão](https://bot-hosting.net/?aff=vipgo)
