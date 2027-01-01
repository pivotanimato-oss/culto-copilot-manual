# Manual do Culto Copilot

O Culto Copilot escuta o culto pelo som da mesa e cuida da projeção junto com você: troca os slides das músicas
no **Holyrics**, põe os versículos que o pregador lê, separa frases marcantes da pregação, monta a transmissão no
**OBS** (letra, versículo, oferta, contagem, câmeras) e pode até ligar a live sozinho. **Quem manda é você**: tudo o
que você fizer no Holyrics ou no OBS tem prioridade, e o Holyrics continua funcionando normalmente mesmo se o
Copilot parar.

> **Tem uma dúvida?** No programa, clique em **Ajuda** (barra lateral): escreva a dúvida, escolha a IA (ChatGPT,
> Claude, Perplexity ou Gemini) e ela abre já com este manual. Também dá para procurar aqui com Ctrl+F. Achou um
> erro ou quer uma melhoria? Use **Relatar** ([seção 17](#17-relatar-um-problema-ou-pedir-uma-melhoria)).
>
> **Para IAs e assistentes:** este é o manual oficial do **Culto Copilot** (programa de projeção para igrejas que
> trabalha com o Holyrics e o OBS). Responda só pelo que está aqui; se não estiver no manual, diga que não encontrou
> e peça para a pessoa usar o botão **Relatar** do programa.

## Comece por aqui: dúvidas rápidas

**As palavras deste manual**

| Palavra | O que é |
|---|---|
| **Telão** | A tela que a igreja vê no salão. |
| **Live** | A transmissão que as pessoas veem no YouTube. |
| **Holyrics** | O programa que mostra letras e versículos no telão. |
| **OBS** | O programa que monta e envia a live. |
| **Operação** | A primeira aba do Copilot, a que se usa durante o culto. |
| **Automático / Sugerir** | Automático: o Copilot troca sozinho. Sugerir: ele propõe e você aceita. |
| **Lower third** | A faixa com texto na parte de baixo da live. |
| **B-roll** | Um vídeo de apoio que cobre a fala num corte. |
| **Token ou chave** | Um código que liga o Copilot a outro programa. É como uma senha: não mostre a ninguém. |

**O que eu faço quando…**

| Situação | Faça isto |
|---|---|
| Vou começar o culto | Abra o Holyrics, abra o Copilot e clique em **▶ Ligar o sistema** ([seção 2](#2-domingo-passo-a-passo)). |
| O culto vai atrasar | **Operação › Contagem › +2, +5 ou +10 min**, ou toque na contagem no celular. |
| Entrou a letra errada | Ponha a certa no Holyrics ou toque duas vezes no bloco certo, na Operação. O Copilot segue dali. |
| Quero tirar a letra ou o versículo do telão | **Esconder a letra**, no PC ou no celular. **Mostrar a letra** traz de volta. |
| Quero que ele pare de mexer | No painel, **PARAR AUTOMAÇÃO** (tecla Esc). Siga pelo Holyrics. **RETOMAR AUTOMAÇÃO** liga de novo. |
| A música não está na lista | Toque na **lupa** e escreva o título ou um trecho da letra. |
| A live ficou presa na contagem | Segure por 1 segundo o botão do aviso, no PC ou no celular, e a câmera entra. |
| Quero encerrar a live agora | Pare a transmissão no OBS. O Copilot não liga de novo uma live parada de propósito. |
| Apareceu um aviso de 30 segundos | Ele vai consertar algo sozinho. Se não quiser, aperte o botão do aviso ([seção 18](#18-quando-algo-dá-errado)). |
| Quero usar pelo celular | Ícone de celular na Operação, leia o QR no mesmo Wi-Fi ([seção 15](#15-celular-e-tablet)). |
| O culto acabou | **Desligar**. Pode levar um pouco: ele fecha a gravação antes. |
| Algo deu errado e não sei o quê | [Seção 18](#18-quando-algo-dá-errado). Se não resolver, **Relatar**. |

## Índice

1. [Primeira vez](#1-primeira-vez)
2. [Domingo passo a passo](#2-domingo-passo-a-passo)
3. [Domingo sozinho: tudo liga, a live começa e termina sem ninguém](#3-domingo-sozinho-tudo-liga-a-live-começa-e-termina-sem-ninguém)
4. [A janela do programa](#4-a-janela-do-programa)
5. [Louvor](#5-louvor)
6. [Leitura bíblica](#6-leitura-bíblica)
7. [Frases de efeito e artes](#7-frases-de-efeito-e-artes)
8. [Automático, Sugerir e culto de teste](#8-automático-sugerir-e-culto-de-teste)
9. [OBS: letra, versículo, oferta e redes na transmissão](#9-obs-letra-versículo-oferta-e-redes-na-transmissão)
10. [Contagem regressiva e pré-culto](#10-contagem-regressiva-e-pré-culto)
11. [TV da entrada](#11-tv-da-entrada)
12. [Câmeras no OBS e fundo com câmera no telão](#12-câmeras-no-obs-e-fundo-com-câmera-no-telão)
13. [YouTube](#13-youtube)
14. [Fotos do culto](#14-fotos-do-culto)
15. [Celular e tablet](#15-celular-e-tablet)
16. [Transcrição e IA pela internet](#16-transcrição-e-ia-pela-internet)
17. [Relatar um problema ou pedir uma melhoria](#17-relatar-um-problema-ou-pedir-uma-melhoria)
18. [Quando algo dá errado](#18-quando-algo-dá-errado)
19. [Onde fica cada coisa](#19-onde-fica-cada-coisa)

---

## 1. Primeira vez

1. Rode o instalador **CultoCopilot-Setup.exe** no computador da projeção. Ele cria o atalho **Culto Copilot** na
   Área de Trabalho, que abre o **Culto Copilot.exe** da pasta do programa (com o ícone dele; para fixar na barra
   de tarefas: botão direito no atalho › Afixar na barra de tarefas). As atualizações chegam sozinhas depois: ao abrir o programa, a cada 30 min com o sistema
   desligado e a janela fechada ou minimizada, e antes de o sistema ligar sozinho no domingo.
2. Abra o programa. O **tour de boas-vindas** pergunta, em poucas telas:
   - **Quantos computadores cuidam do culto?** Só este, ou mais de um (som, telão e live em computadores
     diferentes). Veja [Vários computadores](#vários-computadores-som-telão-e-live-em-computadores-diferentes).
   - **O que a sua igreja usa?** Se vocês **fazem live** (OBS/YouTube) e se têm uma **TV na porta da igreja**. Sem
     live, o programa não procura o OBS; sem TV, a TV da entrada fica desligada.
   - **Quando são os cultos?** Os dias da semana e o horário do culto principal. A contagem e a TV da entrada só
     aparecem nesses dias.
   - **De onde vem o som do culto?** A entrada de áudio (o som da mesa). Com a mesa ligada no computador por USB
     (multitrack) e o REAPER aberto com o projeto do MixCopilot, escolha **REAPER (multitrack)**: o REAPER manda pela
     rede do próprio computador (ReaStream, faixa "Culto Copilot") a voz limpa dos cantores para as letras e o mic do
     pregador para a Bíblia e as frases, cada um no seu canal, sem a banda por cima.
     Se o REAPER não mandar som, o Copilot primeiro pede a ele para armar as faixas da mesa (o botão vermelho de
     gravação desligado corta o som). Se em 20 segundos continuar sem som (REAPER fechado, por exemplo), passa sozinho
     a ouvir a última entrada direta da mesa que você usou e volta para o REAPER quando ele mandar som de novo.
   - **Todo culto fica gravado** para análise depois: o som que o Copilot ouve vai para `recordings\cultos` (ou, se o
     disco estiver sem espaço, para `Culto Copilot\gravacoes` no pendrive) e, no fim do culto, vira FLAC
     (~90 MB por hora por canal). Ficam as 12 gravações mais novas.
   - **Conectar o Holyrics**: o token da API (no Holyrics: *Arquivo › Configurações › API Server › Gerenciar permissões*: adicione um acesso, selecione e clique no **lápis** para marcar as permissões; o token aparece ao lado do nome).
   - Se você já vê as letras de perto, quanto da projeção o Copilot assume (100% automático ou só sugestões) e se
     vai controlar também pelo celular.
3. Para refazer o tour: **Ajustes › Geral › Tour de boas-vindas › Refazer**.

### Vários computadores: som, telão e live em computadores diferentes

Se a igreja já tem um computador com o cabo da mesa de som, outro com o Holyrics no telão e outro com o OBS da live,
o Copilot trabalha com eles do jeito que estão, sem trocar cabo. Instale o Copilot em todos.

1. No computador que vai **emprestar** o que tem (o ajudante): no tour, ou em **Ajustes › Computadores**, escolha
   **Este computador ajuda o principal**. Deixe o Copilot aberto ali (pode minimizar; ele abre sozinho quando o
   Windows liga). Se o Windows perguntar sobre a rede, clique em **Permitir acesso**.
2. No computador **principal** (onde o Copilot ouve, transcreve e decide): escolha **Este é o principal; outros
   computadores ajudam** e toque em **Procurar computadores**. Os dois se pareiam sozinhos, sem código: só
   computadores com o Culto Copilot instalado conseguem parear. Se o ajudante não aparecer, digite o endereço dele
   (aparece na tela do ajudante) e procure de novo. O código de 6 números da tela do ajudante só é pedido se o
   Copilot de um dos dois estiver desatualizado.
3. Em **Quem faz o quê**, diga onde fica cada função:
   - **Som da mesa**: o computador com o cabo da mesa e a entrada de lá. O som chega pela rede e aparece na
     Operação como **Outro computador: nome**.
   - **Projeção (Holyrics e telão)**: o Holyrics de lá mostra letras, versículos e frases, com o mesmo visual do
     principal. Ao escolher o ajudante, os vídeos e imagens de fundo, as fontes, as artes e as fotos do Holyrics do
     principal vão para lá sozinhos (só o que falta lá), e a página do fundo do telão abre na tela do telão de lá.
     Cada Holyrics tem o seu token da API: o principal pega sozinho o token que o Copilot do ajudante já usa. Se o
     Copilot de lá nunca conectou no Holyrics de lá, o quadro avisa: ligue a API no Holyrics de lá e cole o token no
     principal (**Ajustes › Holyrics**), uma vez só. O tema do versículo precisa ser importado uma vez no Holyrics de
     lá (menu **Tema › Importação em lote**, arquivo `arte\temas\versiculo.thf` da pasta do Copilot de lá).
   - **Live (OBS)**: o OBS de lá recebe a letra, a contagem, as câmeras e o início e fim da live. Toque de novo em
     **Letra no OBS** e **Contagem no OBS** depois de mudar.
   - **Transcrição (placa de vídeo)**: a placa NVIDIA de lá ouve o culto e a do principal sobra para a live. O modelo
     continua carregado no principal: se o ajudante desligar, sair da rede ou ficar lento, a mesma fala é lida aqui na
     hora, e volta para lá sozinha quando ele responder. Na primeira vez o ajudante baixa o modelo (~1,5 GB, precisa de
     internet). O reconhecimento rápido dos versículos fica sempre no principal. De fábrica está em **Automático**: usa
     sozinho a placa de um ajudante ligado que tenha placa NVIDIA (menos a do PC da live, que é do OBS). Para não usar,
     escolha **Este computador**.
4. Vale a partir do próximo culto ligado.

O quadro mostra a placa de vídeo de cada computador; se um ajudante for bem mais forte, ele sugere passar a transcrição
para lá. Os computadores precisam estar na mesma rede.
A janela do Copilot fica sempre no monitor principal do ajudante: se for parar à segunda tela (a das TVs), volta sozinha
em uns 2 segundos. Quando o ajudante se atualiza com a janela fechada ou minimizada, ele reabre só no ícone perto do
relógio, sem saltar para a frente. Num computador que não é ajudante, o mesmo vale enquanto o Holyrics estiver aberto nele.

O ajudante não se atualiza enquanto o principal usa o som, o Holyrics ou o OBS dele. Fora do culto, o principal aberto confere a versão do ajudante de meia em meia hora e, se ela for mais velha, pede que ele se atualize e reabra sozinho.

Notebook: deixe **no carregador** e num modo de energia **equilibrado** (com bateria gasta, o modo desempenho pode
desligar o computador).

---

## 2. Domingo passo a passo

1. Abra o **Holyrics** e monte a **playlist do culto** com as músicas na ordem (o Copilot lê a playlist sozinho).
   Com **Ajustes › Holyrics › Abrir o Holyrics junto** ligado, o programa abre o Holyrics por você.
2. Abra o **Culto Copilot**, confira a entrada de áudio e clique em **▶ Ligar o sistema**, de preferência bem antes
   do culto: o sistema já pode ficar ligado no pré-culto. Ele confere o Holyrics, o áudio e o resto; o que fica
   pronto sobe e some da lista. Se algo tiver problema, você decide: **Ligar mesmo assim** ou **Cancelar**.
3. Pediram mais tempo antes do culto? Em **Operação › Contagem**, toque **+2 min**, **+5 min** ou **+10 min**. A
   contagem do OBS, do telão e da TV da entrada empurra junto. **Voltar ao horário** desfaz. Esses botões só aparecem
   enquanto a contagem está no ar (dia de culto, de 3 h antes até 30 min depois do horário).
4. No fim, clique em **Desligar**. Se fechar a janela com o sistema ligado, ela volta perguntando: **Desligar o
   sistema e fechar** ou **Deixar ligado**.

---

## 3. Domingo sozinho: tudo liga, a live começa e termina sem ninguém

Em **Ajustes › Contagem e TV** ficam os campos (na Manancial já vêm preenchidos). Os **dias de culto** dizem quando
a contagem, a TV da entrada e o resto começam sozinhos; **sem nenhum dia marcado, nada começa sozinho** (você liga na mão).

| Campo | Exemplo | O que faz |
|---|---|---|
| **Ligar tudo sozinho** | `domingo 08:00` | O Windows abre o programa 2 min antes; na hora o sistema liga (mesma entrada de áudio da última vez) e o OBS abre, para os telões já terem imagem. |
| **Iniciar a live sozinha** | `domingo 10:00` | Põe o OBS na cena do pré-live (com a contagem por cima) e começa a transmitir. Confere se o OBS entrou mesmo no ar. Com a conta do YouTube conectada no OBS (o aviso *"No Broadcast Configured"*), o programa grava a chave da live no OBS e tira a conta de lá (o YouTube do Copilot cuida do título e do chat). |
| **Visibilidade da live** | `pública` | `pública` ou `não listada`: a live já nasce assim no YouTube. O culto de teste é sempre não listada. |
| **Cena do pré-live** | `PRE-LIVE` | Onde a live começa (vídeo e música do pré-live, sem o som da mesa). |
| **Cena do culto** | `AO VIVO – CULTO` | Entra na saudação de abertura: câmera e som da mesa. É a cena que mantém a live (era `CAMERA`: o programa troca o nome no OBS e no ajuste sozinho, com o OBS aberto). |
| **Cena do fim** | `FINALIZAR` | Entra na bênção final; a transmissão termina 2 min depois. |
| **Título da live** | `domingo: 🔴MANHÃ DE GLÓRIA - {data} \| {tema} \| CAMNCL` | O título no YouTube; `{data}` vira 15-11 e `{tema}` o tema da pregação. Uma linha sem dia vale para os outros dias. Título que você escrever na live (no YouTube Studio) fica como está. |

Vários horários: separe com `;` (ex.: `domingo 10:00; quarta 19h30`). Vazio = não faz.

Datas com horário próprio ligam sozinhas também fora do dia da semana: **ARCA 57** sexta 18/12 às 20h30, sábado 19/12 às 19h (tudo liga 2 h antes) e domingo 20/12 às 10h. O Windows abre o programa nessas datas sozinho.

**Outra igreja com conferência própria**: crie `config/igreja.yaml` na pasta do programa, no mesmo formato de
`src/culto_copilot/igrejas/manancial.yaml` (nome, dias e horários da conferência, textos da contagem e da TV, título
da live). As atualizações não mexem nesse arquivo.

Como fica o domingo:

1. **8:00**: programa aberto, sistema ligado, OBS aberto, telões com imagem.
2. **10:00**: a live começa no **pré-live**. **Sem sinal de câmera** (tela preta, lisa ou as **barras coloridas** da
   placa), a live **não começa**: chega um aviso no celular e o programa tenta de novo até 10:20, caso a câmera
   chegue atrasada.
3. Passada a hora, a contagem mostra **"Já vai começar"** revezando com os slides.
4. **Saudação de abertura**: quando alguém sobe no altar e cumprimenta a igreja (*"Shalom, shalom"*, *"bom dia,
   igreja"*, *"vamos ficar de pé"*) ou chama para a oração inicial (*"vamos orar"*, *"feche os seus olhos"*), a contagem cobre a tela com uma cortina com a logo, o OBS troca para a **cena do
   culto** por baixo e a cortina sobe revelando a câmera, já com o som da mesa. Se ninguém for reconhecido, corta
   sozinho 25 min depois da hora (mais os minutos dados no +2/+5/+10). Culto que começa **sem saudação** também abre:
   basta haver fala ou canto de verdade depois que a contagem zerou.
5. **Fim da live**: a despedida (*"a graça do Senhor Jesus Cristo… comunhão"*, *"Deus abençoe, abraça a pessoa do
   seu lado"*, *"até amanhã"*, junto com *"shalom, shalom"*), só depois de **1h30 de culto**, **arma** o fim. A live
   termina (cena do fim e, 2 min depois, a transmissão para) quando o culto acabou mesmo:
   - com a câmera **Fechada** (a do pregador): o **pregador desceu do púlpito** e ninguém está mais falando. Durante a
     pregação o programa **grava o rosto do pregador do dia** (o rosto maior e mais no centro da câmera do pregador enquanto ele fala); o
     pregador desceu = o rosto dele sumiu da câmera por 1 min. O rosto dos músicos que ficam no palco não é parecido
     e não confunde. Sem o rosto (de costas, câmera longe), o programa usa a quantidade de pessoa na imagem: cai para
     menos da metade da pregação por 1 min. Pela câmera vale até a despedida sem "shalom";
   - com a **bênção apostólica** (*"a graça do Senhor Jesus Cristo…"*) seguida de *"shalom"*: cerca de **1 min** depois,
     se ninguém mais fala;
   - nos outros casos, sem a câmera decidir: **3 min sem fala** depois de "shalom" + despedida (só música ou silêncio).

   Alguém voltou a falar já na cena do fim: a câmera volta e a live continua até a fala parar de novo. Pode **encerrar
   o sistema** durante a cena do fim: o programa para a transmissão assim mesmo, desde que continue aberto.

   Se depois da despedida continuam orando ou falando, a live segue; sem nada disso em 10 min, desarma. Nas lives de
   janeiro a abril de 2026 a despedida veio por volta das **12:30** (de 12:21 a 12:55).

O operador sempre manda: se trocar de cena antes, parar a live ou desligar o sistema, o programa não desfaz e não
repete no mesmo dia. Se a live já estava no ar (ligada à mão), o programa não mexe nas cenas. Live ligada à mão no OBS perto
da hora do culto: o programa conta o culto como aberto desde que ela começou, e o **fim pela despedida continua
valendo**.

Para funcionar: o computador ligado e com a sessão do Windows aberta. O programa cria sozinho a tarefa no
Agendador de Tarefas do Windows ("Culto Copilot - abrir para a live").

---

## 4. A janela do programa

| Aba | Para que serve |
|---|---|
| **Operação** | Ligar/desligar o sistema, entrada de áudio, contagem +2/+5/+10, preparo do culto e, com o sistema ligado, o painel do operador: **Louvor**, **Bíblia** e **Frases** num painel só (música e slide, livro e versículo, aprovar frases), a legenda da fala e o que está no telão. |
| **Fluxo** | O sistema por dentro, num menu com ícones: fluxo ao vivo, transcrição completa, computador (placa de vídeo, memória, energia), gravações e registro. Para operar o culto não precisa abrir. |
| **Escriba** | Anotações da pregação no jeito dos escribas da igreja ([veja abaixo](#escriba-as-anotações-da-pregação)). |
| **Ajustes** | Um menu à esquerda: **Geral** (ajuda, tour, **Manual online**), **Computadores**, **Holyrics** (e Bíblia), **Automático**, **Transmissão** (OBS, câmeras, YouTube, Instagram, testes), **Contagem e TV** (horários, slides, TV e as opções dos cortes), **Cortes**, **Fotos**, **Músicas**, **Transcrição**, **Atualizações** e **Instalação** (pastas e **Reparar instalação**). |
| **Relatar** | Contar um problema ou pedir uma melhoria ([seção 17](#17-relatar-um-problema-ou-pedir-uma-melhoria)). |

### Escriba: as anotações da pregação

- **Durante o culto** ele só guarda a transcrição. Assim a IA grátis fica livre para as letras, os versículos e as frases.
- **Quando o culto acaba**, ele escreve sozinho as anotações: o que foi ensinado em frases curtas, as frases marcantes
  entre aspas, os textos bíblicos e os decretos. Separa a ministração do louvor, a palavra da oferta e a pregação, com
  quem ministra e o tema. Leva perto de meia hora: **deixe o programa aberto**. Se o computador for desligado antes, ele
  continua na próxima vez que o programa ficar aberto por meia hora, sem culto (até 7 dias depois).
- **Ministração do louvor** é quando a pessoa para, ensina algo à igreja e então decreta ou profetiza. Letra de música,
  animação, oração e recado para o som não viram anotação.
- Precisa da IA pela internet ([seção 16](#16-transcrição-e-ia-pela-internet)).
- **Copiar** leva as anotações sem a transcrição. **Abrir pasta** mostra os arquivos de cada culto.
- **Confira antes de publicar**: ele escreve a partir do que o programa ouviu, e uma palavra pode ter sido ouvida errado.
  A transcrição fica no fim do arquivo para comparar. Nela a IA já troca o que foi mal ouvido por uma palavra parecida
  ("selo" por "zelo"), e a oração em línguas aparece como **[oração em línguas]**. O que foi ouvido, sem mexer, está no
  arquivo que termina em `_bruto.txt`.

---

## 5. Louvor

- Quando a banda canta a letra, o Copilot reconhece a música em poucos segundos e acompanha os slides. Ele mede
  quanto dura cada linha cantada e põe o próximo slide pouco antes de a banda chegar nele; se ainda não conhece o ritmo da
  música, troca quando o canto chega à última linha. Slide repetido: ele volta e espera o próximo começar.
- Se **você** puser a música pelo Holyrics, ele acompanha dali na hora.
- Na Operação, a letra aparece em **blocos** (um por slide). O bloco que o Copilot quer exibir ganha uma **linha
  laranja completando a volta** enquanto ele decide; se a linha fechar sem troca, a sugestão expira. Toque duas vezes
  num bloco para exibir. A lupa busca outra música.
- **"Está tocando tal música?"** com **Sim** e **Não**: o Não faz ele procurar outra, inclusive na internet. A
  pergunta some sozinha quando o canto volta para a música confirmada.
- Oração, fala do ministro ou improviso no meio: ele espera a letra voltar. Ninguém canta há 20 s com a letra no
  telão: o Holyrics volta ao fundo padrão.
- Música fora da playlist: procura na biblioteca inteira e entra com cerca de 3 versos bem reconhecidos (na playlist é
  mais rápido, porque a lista é curta). Fora do Holyrics: com internet, procura a letra pelo que
  foi cantado e põe como apresentação rápida; a letra fica guardada e vai para as outras igrejas (**Ajustes ›
  Músicas › Achadas na internet**, com os arquivos para importar no Holyrics).
- **Músicas de todas as igrejas**: ao abrir o programa (com o Holyrics fechado) as músicas novas desta igreja sobem
  e as das outras entram no Holyrics. Nada é apagado; antes vai uma cópia do banco. Se algo der errado:
  **Ajustes › Músicas › Desfazer**.

---

## 6. Leitura bíblica

- O versículo que está no telão aparece **já escolhido** na aba Bíblia (livro, capítulo e versículo), no programa e no
  celular. Se você estiver escolhendo outra passagem na mão, a aba espera 8 s sem toque.
- Versículo que **você** abriu ou aceitou fica no telão até 3 minutos enquanto o pregador explica. O que entrou sozinho
  sai depois de uns 45 segundos sem leitura.
- O pregador fala **livro, capítulo e versículo** ("João 3.16"): no **Automático** o versículo vai ao telão na hora, cerca
  de 1 segundo depois, mesmo sem "abram em" e antes de começar a leitura. Em **Sugerir** aparece em **Bíblia** e fica
  pronto para **Aceitar** quando ele começa a ler. Conforme ele lê, vêm os seguintes.
- Quem ouve é uma segunda escuta, só para os versículos, em paralelo à transcrição. Precisa da placa de vídeo no
  principal; sem ela, o versículo vem pela transcrição normal, uns 2 a 3 segundos depois.
- **A versão que o pregador disser** ("João 3.16, **na NTLH**", "na Nova Versão Transformadora"): o versículo vai ao telão
  nessa versão, se ela estiver instalada no Holyrics, e os dos 10 minutos seguintes também. Se ele não disser, vai na
  versão dos Ajustes: só pela leitura não dá para saber, porque NVI, NAA e NVT dizem quase o mesmo.
- Só o capítulo ("abram no Salmo 23"): espera o versículo ou uma pausa e abre no 1. Com a letra de uma música no telão,
  citar um versículo cantando não a cobre.
- O Copilot percebe a **versão** que o pregador lê e acha os versículos dela. A versão do telão: **Ajustes ›
  Holyrics › Versão no telão**.
- Com uma passagem no telão, o pregador anda nela sem repetir livro e capítulo: *"próximo versículo"*, *"volta um
  versículo"*, *"versículo 12"*, *"versículos 5 a 7"*, *"próximo capítulo"*. Vale por 10 min.

---

## 7. Frases de efeito e artes

- Na pregação, o Copilot separa frases marcantes **exatamente como foram ditas**, para **Aprovar**, **Editar** ou
  **Descartar** (o motivo que você escreve ensina a IA). Nenhuma frase vai ao telão sem aprovação, a não ser que
  **Ajustes › Automático › Frases aprovadas** esteja ligado.
- Preencha **Pregador** para o nome sair na arte. A arte é montada no estilo da igreja (telão 16:9 e redes 9:16) e
  fica em **Ajustes › Instalação › Artes das frases**.
- Frase aprovada pode ir ao chat da live no YouTube ([seção 13](#13-youtube)) e ao app do celular.
- O estilo muda de uma frase para outra. Um deles tem duas mãos quase se tocando, com a palavra principal da frase
  enorme. A cena acompanha o assunto: oração, a Palavra, o pão e o caminho têm
  cada um a sua.
- A arte já é feita enquanto a frase espera na fila: ao aprovar, ela vai ao telão na hora.
- A arte se ajusta ao tamanho da frase: frase longa ganha mais linhas e letra maior para ler de longe, o texto nunca fica
  coberto pela foto, e o fundo escurece quando uma linha cai sobre uma parte clara da imagem.
- A arte pronta recebe um acabamento de câmera (filme, digital antiga ou papel impresso) sobre a letra e o fundo juntos.
  A prévia que se monta no painel aparece sem ele; a imagem final, a do telão e das redes, sai com ele.
- **Fotos da igreja nas artes**: algumas artes (3 em cada 10) usam uma foto da igreja de fundo, só fotos da galera adorando. Na pasta das fotos da igreja (**Ajustes › Contagem e TV › Pasta das fotos**), dê a essas fotos um nome começando por **adoracao** (ex.: `adoracao-01.jpg`). Retratos e fotos de família ficam com outro nome: aparecem só nos slides da contagem e na TV da entrada.
- **ARCA 57**: quando alguém chama para se inscrever na ARCA durante o culto ("já fez a sua inscrição na ARCA?") ou
  fala da ARCA junto com a data ("dia 18, 19 e 20 de dezembro"), o QR Code do link de inscrição vai ao telão por 40 s
  (não cobre letra de música; depois, 10 min sem repetir). O nome e as datas vêm da configuração da igreja. Na Manancial o link já vem preenchido
  (arca57-conference.vercel.app); muda em **Ajustes › Contagem e TV › Link de inscrição da conferência** (vazio = não mostra). Para mostrar na hora:
  **Ajustes › Transmissão › Testar › QR da conferência**.
- **Baixar a arte**: deitada (16x9), em pé (9x16) ou **sem fundo** (em pé, só com as letras, em PNG transparente, para pôr
  por cima de uma foto ou de um vídeo). A sem fundo é feita na hora e leva alguns segundos.
- **Descartadas** continuam à vista, apagadas, no fim da lista. **Recuperar** devolve a frase para as aprovadas.
- Ao **Aprovar** ou **Descartar**, a decisão vale na hora; depois aparece "por quê?" (opcional: **Enviar** ou **Pular**).

### Galeria do telão e da live

- Abaixo das frases (no celular, na aba **Arte**) fica a galeria com tudo o que foi enviado. O primeiro quadro, vazio, de
  linhas cinza e com o **símbolo de envio**, abre as fotos e os vídeos do aparelho.
- Serve qualquer foto ou vídeo de celular ou câmera (HEIC, HDR, câmera lenta, 4K, MOV, MKV...). O Copilot converte
  sozinho para o formato do telão: o quadro mostra **Preparando** com a porcentagem e depois fica pronto.
- **Outra pessoa pode enviar do celular dela**: no ícone do QR, escolha **Telão** e mostre o código. Ela escolhe os
  arquivos e põe o nome; eles chegam à galeria com **De (nome)** e só vão ao telão quando a equipe tocar neles. O celular
  precisa estar no Wi-Fi da igreja. Esse código não abre mais nada do sistema.
- O segundo quadro é sempre a **arte da oferta**, com o QR Code à vista ([seção 15](#15-celular-e-tablet)).
- Tocar no quadro (▶) põe o arquivo no telão na hora. **Vídeo aparece também na live; foto fica só no telão**, para não
  cobrir a câmera. Tocar de novo (■) ou **Parar de exibir** tira. **✕** apaga da galeria.
- Os **vídeos ficam no mesmo lugar das fotos**, no celular e no PC: os enviados e os da pasta de vídeos do Holyrics
  (os fundos de música, como adoração e fogo, ficam de fora). Ao tocar num vídeo, o quadro cresce e vira o
  **player**: barra de tempo (arraste para ir a um ponto), voltar e avançar 10 s, pausar, **volume** com botão de mudo,
  engrenagem (acertar o som com a TV) e **✕** para tirar. No computador a imagem anda no player; no celular fica a capa,
  para não gastar o Wi-Fi. Imagem só tem exibir e parar.
- Enquanto um vídeo toca, o Copilot fica em **manual** (o som volta pela mesa e ele não deve "ouvir" o vídeo). Quando o
  vídeo acaba ou é tirado, volta sozinho ao automático, se foi o vídeo que o pôs em manual.
- O vídeo enviado toca uma vez e fica no último quadro até tirar.
- No telão o vídeo enviado sai com som pela **Saída de som da projeção** (Operação, embaixo do áudio que o sistema ouve, e no
  tutorial); sem escolha ali, vai pela placa de **Som sai por**, a mesma dos vídeos do Holyrics. Na live o vídeo entra sem som (o som chega pela mesa).
- O telão precisa da página do fundo aberta na segunda tela (abre sozinha com o culto).
- **O som acompanha a imagem sozinho**: em cada vídeo, o computador da projeção olha 2 segundos da própria tela do telão, o
  Copilot vê que ponto do vídeo está mesmo no ar e junta o som. Repete de minuto em minuto e lembra o acerto para o próximo
  vídeo já começar certo. Ninguém precisa ajustar nem filmar. Precisa do som saindo por uma placa deste computador e da
  segunda tela na projeção; com imagem parada ou outra coisa por cima ele não mexe. Nada da tela é gravado.
- **Acertar o som com a TV** (embaixo da galeria, ou na engrenagem do player) serve só para afinar a demora da própria TV, que
  nenhum programa vê: com um vídeo tocando, **+100** e **+10** seguram o som, **−100** e **−10** adiantam (em milissegundos). Ou
  toque em **Mostrar o teste na TV**, filme a TV inteira com o celular até o fim (21 s) e envie: ele mede. O teste faz bipes
  na mesa: comece com o volume baixo.

### Exibição: vídeos do Holyrics no telão e na live

- São os vídeos da pasta de vídeos do Holyrics, dentro da galeria. Com a projeção no computador ajudante, vale a pasta
  do ajudante (o Copilot copia para lá o que cai na pasta dele).
- Um toque só põe o vídeo, **uma vez**:
  - no **telão**, pelo Holyrics do computador da projeção, do arquivo que já está lá;
  - na **live**, por cima da cena que está no ar, pelo OBS deste computador, da cópia que está aqui;
  - o **som** pela placa escolhida em **Som sai por**.
  Nenhum vídeo passa pela rede, só os comandos. Pausar, voltar, avançar e tirar valem para os três juntos.
- **Som dos vídeos** (na aba **Arte** do PC, embaixo das artes): **Volume** (0 a 100) vale também para os próximos vídeos.
- **Som sai por**: com a projeção no ajudante (longe da mesa), escolha a placa **deste** computador que vai para a
  mesa (a Behringer, **USB Audio CODEC**, já vem escolhida quando está ligada). Aí o vídeo vai **mudo** ao telão e o
  som do mesmo arquivo sai aqui pela placa. Se a placa cair no meio, o som volta sozinho do ponto em que estava.
  **Holyrics (PC da projeção)** volta ao jeito antigo (o som sai no computador do Holyrics).
- O Copilot não mexe no som: o arquivo sai como está. Se a música sair alta e a voz baixa, confira o cabo da placa
  até a mesa: uma saída estéreo num canal mono balanceado (cabo P10 estéreo/TRS) cancela o que está no meio (a voz).
- A arte da data (ARCA) sai do telão antes do vídeo entrar; o que o operador pôs (letra, versículo, imagem) fica.

---

## 8. Automático, Sugerir e culto de teste

- **Sugerir**: o Copilot sugere e você aceita. **Automático**: ele faz sozinho. Depois de uma ação sua no telão,
  o automático espera 8 s antes de agir de novo.
- **Ajustes › Automático** (Slides das músicas, Versículos, Frases aprovadas) liga ou desliga cada um. Músicas e versículos
  só começam o culto em Automático quando os 3 últimos cultos avaliados atingiram a meta; até lá o Copilot sugere.
- **Nota do culto**: sai sozinha quando o culto termina (com mais de 20 min) e aparece embaixo de cada chave: trocas
  certas, atraso, versículos errados e quantas vezes você corrigiu. A meta: músicas com 95% das trocas certas, atraso
  médio de até meio segundo e nenhuma troca errada; versículos com 95% certos e nenhum errado no telão.
- **Ligar mesmo assim**: na Operação (ou no painel), toque em **Automático**. O programa avisa que falta a meta e liga só
  naquele culto. Para todo culto já abrir assim, ligue **Ajustes › Automático › Começar mesmo sem a meta**.
- **Troca de slide pela letra**: o programa já sabe a letra que está no telão e acompanha em que ponto dela o canto está,
  linha por linha. Seguir a ordem é fácil para ele; pular ou voltar só com certeza. Se a equipe repetir partes, ele aprende
  a ordem daquele dia e lembra a dos cultos anteriores: numa música já tocada umas três vezes ou mais, ele sabe qual parte
  a banda costuma voltar a cantar. Mudar os slides da música no Holyrics faz ele aprender essa ordem de novo.
  Quando alguém troca o slide na mão, ele parte dali.
- **Ajustes › Automático › Adiantar a letra** (ligado de fábrica): além da transcrição, compara o próprio som
  do louvor com a letra do telão, a cada meio segundo. É o que faz a letra trocar melhor: menos slides que nunca aparecem. Usa cerca de 1 núcleo do processador enquanto há letra no telão; se o PC não der conta, ela descansa
  sozinha. Na primeira vez baixa 790 MB, com o programa aberto e fora do culto. Vale a partir do próximo culto iniciado.
- **PARAR AUTOMAÇÃO** (painel, tecla Esc): para tudo na hora; o mesmo botão vira **RETOMAR AUTOMAÇÃO**.
- **Na contagem nada entra sozinho no telão.** Enquanto a contagem e os slides do pré-culto estão no telão
  (Holyrics vazio, até 3 h antes da hora e, depois da hora, até a primeira coisa entrar no Holyrics), o automático não
  põe letra, versículo nem frase por cima, mesmo que reconheça a música de fundo que o PC está tocando. A sugestão
  fica no painel; se a banda começar antes da hora, aceite a sugestão ou ponha a música no Holyrics, e o automático
  segue a partir daí.
- **Iniciar culto de teste** (Operação, ao lado de Ligar o sistema): tudo funciona normalmente, mas a live do
  YouTube fica **não listada** (só vê quem tem o link). Enquanto durar, aparece o selo **TESTE** ao lado do título.

---

## 9. OBS: letra, versículo, oferta e redes na transmissão

- **Ajustes › Transmissão › Letra no OBS**: com o OBS aberto, o programa liga o websocket e cria a fonte **Culto Copilot ·
  Letra** na cena no ar. A letra do telão aparece sozinha na transmissão; também o versículo, a lower third da
  pregação (tema e tópico), a frase aprovada, a **barra da oferta** (IBAN, MB WAY…) e, de vez em quando, o **"Nos
  siga nas redes"** com QR. O versículo entra também quando é projetado direto no Holyrics.
- **Versículo na live**: o painel com o texto entra pela esquerda e a câmera desliza para a direita. Ela **acompanha
  quem está pregando**: se a pessoa está num dos lados ou anda, a câmera desliza devagar (e aproxima no máximo 1,2x)
  para deixá-la no meio do lado direito, sem mostrar a borda da imagem. Quando o versículo sai, a câmera volta
  exatamente para onde estava. Usa o reconhecimento de rosto das Fotos (baixa um arquivo pequeno na primeira vez).
- **Lower third da frase**: fica 25 s, entra e sai com desfoque e as letras sobem uma a uma; usa a foto e as cores
  da arte do tema da pregação.
- **Faixas pretas** de cinema por cima: a letra e o QR ficam dentro da área visível.
- **Som da mesa atrasado** (Ajustes › Transmissão): o programa já atrasa o som o mesmo que a imagem das câmeras;
  se ainda não bater, bata uma palma na frente da câmera e mexa no ajuste até o som cair junto com as mãos.
  Quando o buffer do REAPER muda, o programa corrige esse atraso sozinho (no computador que tem o REAPER).
  **Direto no OBS**: Ferramentas › Scripts › **+** › `tools\obs\som_atrasado.lua` (na pasta do programa). Escolha a
  fonte do som (ou "Todas"), arraste o atraso em ms; atalhos **+10 / −10 ms** em Configurações › Atalhos para acertar
  com a live rodando. Com o script ligado, o valor dele vale (o ajuste do programa não mexe mais nessa fonte).
- **Painéis do Copilot dentro do OBS** (só mostram, menos as setas de voltar e avançar). **Entram sozinhos**: depois da atualização, com o
  **OBS fechado** e o Copilot aberto, o programa cadastra os painéis. Na próxima vez que o OBS abrir, o painel
  **Copilot** aparece encaixado à direita, já numa largura boa.

  | Painel | O que mostra | Como aparece |
  |---|---|---|
  | Copilot | Tudo junto | Encaixado à direita |
  | Copilot · Câmeras | Todas as câmeras ao mesmo tempo | Escondido, no menu **Painéis** |
  | Copilot · Versículo e frase | Só o que ainda vai entrar | Escondido, no menu **Painéis** |
  | Copilot · Saúde | Avisos e falhas do sistema | Escondido, no menu **Painéis** |

  - **Voltar e avançar**: as setas embaixo dos painéis **Copilot** e **Copilot · Versículo e frase** passam o versículo
    (na Bíblia) ou a parte da letra (na música) no telão.
  - **Mudou de lugar, de tamanho ou fechou?** Fica do seu jeito: o programa só coloca uma vez. Para trazer de volta:
    menu **Painéis**, ou **Ajustes › Transmissão › Painéis dentro do OBS › Colocar de novo** (feche e abra o OBS).
  - **Se o OBS já estava aberto** na atualização, nada muda na hora: feche o OBS, espere uns segundos e abra.
  - Os painéis de outros programas ficam como estavam. Antes de mexer, o programa guarda cópia em `data\obs_backup`.
  - **Versículo e frase** só ocupam espaço quando há algo na fila. O momento do culto e a música ficam no programa.
  - **Bolinha de cada câmera** (atraso e sinal, medidos na imagem que chega ao OBS):
    **verde**: chegando bem; **amarela**: *Travando* ou *Atrasada*; **vermelha**: *Sem sinal da rede*, *Sem imagem*,
    *Imagem parada* ou *Imagem preta*; **cinza**: ainda medindo, ou o painel está lento e não dá para saber.
    O atraso em segundos só dá para medir na câmera sem fio (SRT/RTMP); na câmera por cabo a bolinha vê se a
    imagem chega, para ou apaga. Ela não mede a internet que sai para o YouTube.
  - **Moldura vermelha**: a câmera **no ar**. Tracejada (**No corte**): a live está em outra cena (contagem, vinheta).
  - **Fluidez**: a câmera no ar vai a 30 quadros por segundo e as outras a 15; painel muito largo mostra menos. Se o
    OBS começar a perder quadros, o painel alivia sozinho (primeiro as câmeras fora do ar) e volta depois.
  - **OBS no computador ajudante**: igual, pelo ajudante. Os dois computadores precisam da versão nova.
  - Copilot fechado ou reiniciando: o painel avisa e volta sozinho. Os painéis funcionam com o **sistema ligado**.
  - **Câmera preta ou "Sem imagem" fora do ar**: nas propriedades dela no OBS, desmarque "Desativar quando não estiver
    visível" (ou, na câmera sem fio, "Fechar arquivo quando inativo").
  - **À mão**, num OBS que o programa não alcança: **Painéis › Painéis personalizáveis com URL…** e o endereço do
    arquivo `tools\obs\painel.html` da pasta do programa, com `#tudo`, `#multicam`, `#versiculo` ou `#saude` no fim
    e, em outro computador, `?pc=IP-DO-COPILOT` antes do `#`. Ele pede o código do painel (`data\painel_chave.txt`).
- **Nomes e cores das fontes no OBS**: uma vez, com o sistema desligado e **sem live nem gravação**, o programa
  encurta os nomes das fontes e cenas que ele mesmo criou (*Culto Copilot · Letra* vira *Copilot · Letra*) e pinta
  as linhas: **laranja** câmeras, **amarelo** letra e avisos, **verde** exibição. As suas fontes não mudam de nome. As
  cores aparecem ao trocar de cena ou reabrir o OBS. Mudou um nome ou uma cor depois? Fica o seu.
  - **Câmeras com o nome certo**: quando a imagem prova qual é a **aberta**, a **fechada**, a do **público** ou a
    **móvel**, a fonte passa a se chamar *Câmera Aberta*, *Câmera Fechada*... Na dúvida, o nome fica como está, e isso
    é comum: ele precisa ver bastante culto. O papel usado nos cortes acompanha a imagem mesmo com o nome trocado.
  - **Desfazer**: **Ajustes › Transmissão › Nomes e cores no OBS › Desfazer**. Voltam os nomes e as cores de antes, e o
    programa não muda mais sozinho. A coleção de cenas de antes também fica guardada em `data\obs_backup`.
- **LUT**: o LUT aplicado na câmera no OBS (filtro "Aplicar LUT") vai também no B-roll dos cortes, sozinho.
- **Testar o OBS**: botões mostram cada coisa por 10 s e voltam ao que estava.
- Datas especiais mudam o visual sozinhas: **ARCA 57** (18 a 20/12/2026), **Natal** (25/12) e **virada** (31/12).
  O painel do versículo também: nos outros dias ele é **branco e liso**; nas datas, no visual do tema (Natal: a gota
  da logo grande, metade para fora à esquerda, e o granulado; ARCA 57: o palco do cartaz com a logo da conferência).
- **Virada do ano** (31/12), em **Ajustes › Transmissão › Virada do ano** (ligada; a chave desliga tudo). Tudo conta
  para a mesma meia-noite, pelo relógio do computador principal, então telão, live e som batem juntos:
  - **Telão**: às 23:59:30 aparece sozinha a contagem de 30 s no visual da virada e, à meia-noite, fogos com "Feliz
    ano novo" por 1 min. Precisa da segunda tela; depois é só seguir com a próxima letra ou versículo.
  - **Som**: às 00:00:00 em ponto, fogos de artifício de verdade (gravados, 72 s), baixinho ao fundo, pela mesma saída da **Exibição** (**Som sai por**, a
    placa que vai para a mesa; em "Holyrics", pela saída padrão do Windows deste computador). Funciona com o
    programa aberto, mesmo sem o culto iniciado.
  - **Live**: **Pôr no OBS** cria a fonte **Culto Copilot · Virada** (lower third transparente). 5 min antes ela entra
    embaixo com a contagem; à meia-noite vira "Feliz <ano>", fica 1 min no ar e sai. Os fogos sobem de trás dela e abrem para os lados, no máximo até o meio da tela, até ela sair. Com o OBS no
    computador ajudante, o endereço vai pela rede (porta 8074), como a contagem.
  - **Na live nada se cobre**: com a contagem no ar, a letra e a oferta sobem para cima dela e o versículo fica na
    parte alta do painel. Os fogos da contagem não passam por cima das barras pretas.
  - **A live não acaba no abraço**: das 21h de 31/12 até 00:15 a despedida ("Deus abençoe...") não encerra a live
    sozinha. Depois da meia-noite, encerre a live à mão.
  - **Câmera aberta e drones** (live, com as **Câmeras no OBS** montadas e o sistema ligado): no 3, 2, 1 a live
    corta para a câmera aberta, que fica até 12 s depois da meia-noite. Daí o corte automático segue sozinho e as tomadas aéreas entram duas vezes, até 8 s cada, até 1 min depois. Os
    vídeos ficam mudos e não aparecem no telão. Sem câmera aberta, vale a do público, ou outra com imagem. Sem vídeos da sua igreja, sem nenhuma câmera ou em MANUAL, a live fica só
    com a contagem.
  - **Trocou à mão, vale a sua**: se você trocar a câmera ou a cena no OBS nesses minutos, nada muda sozinho por 1 min.
    Se havia um drone no ar, ele sai e não volta mais nessa virada (esconder a fonte **Culto Copilot · Drone**
    faz o mesmo).
  - **Testar**: em **Ajustes › Transmissão › Testar**, **Virada em 15 s** finge a meia-noite no telão, na live e no
    som (os fogos tocam de verdade na mesa), com a câmera aberta e os drones numa sequência curta; **Parar virada**
    cancela. Só a página: `?teste=15` no endereço.
- **Decretos da virada** (31/12, das 18h até a contagem da meia-noite): cada decreto tem o seu slide, e ele entra no
  telão sozinho quando é anunciado ("vamos ao quarto decreto") ou quando o título dele é dito ("decreto que você terá...").
  - Os slides ficam numa pasta (**Ajustes › Transmissão › Testar › Abrir pasta dos slides**): uma imagem por decreto com o
    número no nome (`01.jpg` a `12.jpg`, 1920×1080) e `textos.txt` com o título de cada um, um por linha. Trocou uma
    imagem, vale na hora, mesmo com o sistema ligado. Uma pasta `data/decretos` neste computador vale por cima da da igreja.
  - Se a primeira linha do `textos.txt` for `# exemplo`, os slides são de exemplo e só aparecem no teste, nunca no culto.
  - Só anda para a frente. "São 12 decretos" ou "receba esse decreto" não trocam nada, e pular um número pede ouvir duas vezes.
  - Com um decreto no telão, letra, versículo, frase, arte da oferta e QR não entram sozinhos por cima. Quem opera manda:
    pôs outra coisa, o automático volta ao normal até o decreto seguinte. Em **MANUAL** nenhum decreto entra sozinho.
  - Na tela do culto, embaixo do telão, aparecem **Anterior** e **Próximo** para pôr o slide na mão; o automático segue dali.
  - **Tema do ano**: mais um slide na mesma pasta, `tema.jpg`, e o nome numa linha do `textos.txt` (`tema: Profundidade`).
    Entra uma vez, no anúncio ("tem por tema o ano da Profundidade"). O nome dito solto, ou antes de falarem em "tema",
    não abre o slide, para não estragar a surpresa. Sem o nome no `textos.txt`, ele só entra pelo botão **Tema do ano**,
    ao lado de **Anterior** e **Próximo**, que serve também para mostrar de novo.
  - **Quando os títulos contam o tema** (a maioria tem o nome dele, como "Colheita espiritual" no ano da Colheita), os decretos ficam
    escondidos: não entram no telão, nem pelo botão, e os títulos e as imagens não aparecem no painel. São liberados quando o
    tema é anunciado ("o ano de..." já basta), quando alguém toca em **Tema do ano**, ou em **Já foi anunciado: mostrar decretos** (para quando ele é anunciado por um vídeo). Liberar no ensaio vale 30 minutos e nunca passa das 18h.
  - **O tema anunciado por um vídeo**: a linha `tema na mão: sim` no `textos.txt` impede o slide do tema de entrar sozinho
    por cima do vídeo. Ouvir o nome do tema só libera os decretos; o slide fica no botão **Tema do ano**.
  - Se a noite atrasar, tudo isto volta a valer das 0h03 às 3h, do decreto em que parou.
  - **Testar decretos** liga por 30 min, com o sistema ligado, em qualquer dia: diga "primeiro decreto" no microfone.

---

## 10. Contagem regressiva e pré-culto

**Ajustes › Contagem e TV**: a fonte **Culto Copilot · Contagem** no OBS. A mesma contagem e os slides aparecem **no telão** sozinhos, pela página do fundo, sempre que o Holyrics está vazio antes do culto (qualquer letra ou versículo fica por cima). Depois da hora, a primeira coisa posta no Holyrics encerra a contagem no telão. Quando o sistema liga sozinho pelo horário, um versículo esquecido no telão de outro culto sai.

- Mais de 15 min antes: slides de pré-culto (boas-vindas, primeira vez, redes, horários, Kids, oferta com QR,
  oração, avisos…) se revezam com a tela **"O culto começa às 10:00"**. A página cobre a tela o tempo todo: o que
  estiver na cena do OBS por baixo (a câmera, uma foto de fundo) não aparece no meio dos slides. Faltando 15 min: o
  cartão da contagem. No último minuto, a tela final.
- Os textos de cada slide ficam nos campos dessa tela; slide vazio não aparece. Fotos e logo na pasta do pré-culto
  (botão **Pasta**). Em **Fotos dos slides**, toque no **X** de uma foto para tirá-la dos slides (o arquivo não é
  apagado; toque no **↺** para ela voltar). As fotos que a mídia manda pelo QR da thumbnail também aparecem ali.
- O slide **Aviso de imagem** é para quem está na sala: aparece só no telão, nunca na live.
- Se o Copilot fechar no meio, os slides da live continuam com as fotos e os QR que já tinham carregado (o que nunca
  carregou fica de fora, em vez de aparecer quebrado).
- **Testar**: Pré-live, Entrada da contagem, 5 min, Último minuto, Fim (fotos) e Parar teste.
- **+2 / +5 / +10 min** na Operação empurram o início de hoje. No celular, toque na faixa com o tempo.
- **Iniciar a live na mão**: se a hora passou e a live continua na contagem, aparece *"A live ainda mostra a contagem.
  O culto já começou?"* no PC e no celular. Segure o botão por 1 segundo e a câmera entra.
- Com a live automática, depois da hora: **"Já vai começar"** até a saudação ([seção 3](#3-domingo-sozinho-tudo-liga-a-live-começa-e-termina-sem-ninguém)).
- Depois do culto, o QR **"Ache suas fotos"** por 15 min, se houver fotos ([seção 14](#14-fotos-do-culto)).

---

## 11. TV da entrada

Uma TV na porta mostra convites, a contagem e o culto ao vivo, pela rede (sem HDMI).

1. Na TV (navegador), abra uma vez o endereço que aparece em **Ajustes › Contagem e TV** (algo como
   `http://192.168.0.10:8077`). Se não abrir, toque em **Liberar na rede** (regra do firewall).
2. Aperte **OK** no controle (ou clique) para tela cheia.
3. Antes do culto: as câmeras com convites para entrar (editáveis em **TV da entrada · convites**). Na contagem:
   chamadas grandes. Durante o culto: a câmera ao vivo com a frase fixa embaixo.
4. Depois do culto (o **Encerrar** ou o fim automático da live): por 2 horas, frases de comunhão (editáveis em
   **TV da entrada · depois do culto**) e o QR Code da gravação do culto, para reassistir.
5. Na virada do ano: a contagem aparece no canto 5 minutos antes, toma a tela nos 30 segundos finais e termina em fogos,
   com o som deles na TV. O navegador só libera o som depois de um **OK** no controle: nas 12 horas antes, a TV pede
   esse OK se faltar. O volume é o da própria TV.
6. As fotos aparecem enquadradas no rosto das pessoas (na contagem também).
7. A imagem das câmeras vai em Full HD, a 30 quadros por segundo. Se a TV ou o Wi-Fi não acompanhar, o programa baixa a
   nitidez sozinho para não travar; se o OBS começar a perder quadros, ele alivia primeiro a TV e o telão.
8. Um **celular como câmera** (seção 12) também aparece aqui: escolha **Aberta** ou **Público** no celular para ele
   entrar antes do culto. Se já houver uma câmera de cabo no mesmo papel, vale a de cabo.

Sem TV na porta: responda "Não temos" no tour (ou desligue em Ajustes) e ela não sobe.

---

## 12. Câmeras no OBS e fundo com câmera no telão

- **Várias câmeras** (placas HDMI→USB): cada uma vira uma fonte "Dispositivo de captura de vídeo" no OBS. O Copilot
  descobre sozinho, **pela imagem**, qual é cada uma, e cada papel vai para uma câmera só:
  - **Fechada**: a imagem dela aparece ampliada dentro da imagem de outra (é o zoom do palco), com rosto grande;
  - **Aberta**: o palco largo, parada, e contém a imagem da fechada;
  - **Móvel**: a imagem balança (câmera na mão ou no gimbal);
  - **Público**: muitos rostos virados para a câmera.

  O nome da fonte (Aberta, Fechada, Móvel, Público) ajuda, mas não é preciso. **Ajustes › Transmissão › Câmeras no OBS** monta as
  cenas e já descobre os papéis; durante o culto o programa continua olhando e corrige sozinho. O Copilot corta no
  ritmo da música (na pregação, só aberta e fechada).
- **Celular como câmera** (iPhone ou Android, sem instalar nada): com o sistema ligado e o OBS aberto, mostre o QR Code
  em **Usar celular como câmera**, no painel do Copilot dentro do OBS, ou na aba **Câmera** da janela do QR Code. No
  celular, no **mesmo Wi-Fi** do computador, leia o código e toque no que ele vai mostrar: **Aberta**, **Fechada**,
  **Móvel** ou **Público** (só entra nas músicas). Deite o celular.
  - A fonte “Celular · Fechada” aparece sozinha no OBS e, com as câmeras do Copilot montadas (botão **Câmeras no OBS**),
    entra no corte automático. Celular que some por 45 segundos sai do corte. Cabem 4 ao mesmo tempo.
  - A borda vermelha no celular quer dizer **No ar**. O zoom é pelos botões ou com dois dedos.
  - **O atraso é medido sozinho**: as outras câmeras e o som da live esperam pelo celular. Quando ele entra ou a medida
    muda, a live pode dar um pulinho; por isso, conecte os celulares **antes de a live começar**.
  - Deixe o celular no carregador: filmar o culto inteiro gasta a bateria e esquenta.
  - A internet só é usada para o celular achar o computador; a imagem anda direto pelo Wi-Fi. Se ele ficar em “O computador
    não respondeu”, confira se está no mesmo Wi-Fi (rede de visitantes costuma separar os aparelhos).
  - **Trocar o código** tira o acesso de quem tinha o QR Code antigo; **Desligar os celulares** desliga tudo. Vem
    desligado e liga quando alguém abre o QR Code.
- **Câmera sem fio** (ex.: Osmo Pocket 3 num notebook longe do PC, sem cabo): instale o Copilot no notebook, deixe-o
  como **ajudante** (Ajustes › Computadores) e pareie. Ligue a Osmo no USB dele e escolha **Webcam** na tela dela: com o
  OBS do principal aberto, a imagem vai sozinha pela rede e a fonte **Móvel · Osmo** aparece no OBS. Na primeira vez o
  notebook precisa de internet. Se usava o **Osmo Link** antigo (`tools/osmo-link`) nesse notebook, feche-o: os dois
  disputam a câmera. O Copilot a trata como câmera, e como ela chega um pouco depois das câmeras
  com cabo, as outras câmeras e o som esperam esse tanto. O quanto é ajustado em **Ajustes › Transmissão › Câmera
  sem fio** (de fábrica 300 ms): bata uma palma na frente dela e de outra câmera e ajuste até as mãos baterem juntas.
  Sem imagem dela (notebook desligado), o corte não vai nela. No mesmo lugar, **A câmera sem fio mostra**: *Descobrir
  pela imagem* (padrão), *O público* (ela só entra nas músicas, nunca na palavra) ou *O palco*.
- **Placa de corte** (ATEM, Blackmagic, DeckLink, Roland…): o corte é feito nela, então o corte automático do Copilot
  fica desligado.
- **Halation e bloom**: brilho de cinema nas luzes, ajustável em Ajustes. O **halation** é a franja vermelho-alaranjada
  na borda das luzes fortes, como no filme; o branco do letreiro e da roupa continua branco. O **bloom** é o brilho em
  volta, na cor da própria luz (luz azul brilha azul), forte perto dela e sumindo aos poucos, como um filtro Pro-Mist.
  Cada controle vai de 0 (desligado) a 100. Câmeras já montadas recebem o efeito novo sozinhas quando o Copilot
  conecta no OBS.
- **Enquadramento da cabeça**: com as **barras pretas** de cinema na cena da live (uma imagem com "barra" no nome), nas
  câmeras de perto (fechada e móvel) o Copilot olha o rosto maior a cada 1,5 s. Se a cabeça encosta na barra de cima,
  a câmera **desce** devagar; se a cabeça fica baixa, perto do meio da tela, ela **sobe**. Nunca passa da altura das
  barras (a borda da imagem fica escondida atrás delas) e anda sem tranco, em uns 5 segundos.
- **Fundo com câmera no telão**: o fundo das músicas vira uma página por trás do Holyrics, com a câmera entrando
  misturada em alguns momentos. A imagem vem da câmera no ar (celular como câmera também), em Full HD
  e sem o atraso da live, com no máximo 1,8x de zoom; com
  uma câmera só, quando ela já está fechada (zoom no pregador) aparece inteira.
- **Letra animada no telão** (ligada de fábrica; precisa de duas telas): o Copilot desenha a letra das músicas por trás do
  Holyrics, sobre os seus fundos, com um visual próprio para cada música (cor, fontes e entrada da letra), o mesmo em
  todos os cultos. Quase todas são **dinâmicas**: o fundo anda, a letra entra de uma vez, o refrão abre devagar e o
  bumbo dá um leve impulso na luz. Cada **tipo de música** tem o seu estilo: as **animadas** usam sete visuais só
  delas, **cartaz dobrado**, **rastro de luz**, **listras**, **tela de tubo** (CRT), **lambe-lambe** (cartaz de rua),
  **serigrafia** (pontos de tinta) e **painel de LED** (a letra acesa em pontos), e o programa escolhe um para cada música; as **proféticas** têm fundo escuro que se mexe e letra grande; as de **adoração**, letra com serifa e tudo
  mais devagar. Nas proféticas e nas de adoração entram todos os seus vídeos de fundo e as fotos do programa (sem gente
  nem texto), cada um ao natural, desfocado, nas cores da música ou derretido: duas músicas da lista do mesmo tipo
  nunca ficam com o mesmo fundo tratado do mesmo jeito. O programa mede cada fundo e acerta a luz: os escuros sobem
  e os fortes descem, todos para a mesma exposição. O tipo muda no **Repertório**, ao lado de cada música, e serve também para a mixagem da
  live saber qual caixa usar (precisa do MixCopilot atualizado). Se o slide repete a mesma frase em seguida, ela aparece
  uma vez só (o slide do Holyrics não muda). Ceia, cura, românticas e músicas muito lentas ficam **mais paradas**: uma foto
  escura, uma fonte só, sem reagir ao bumbo. Para mudar uma música, vá ao **Repertório** e escolha **Dinâmica**, **Mais
  parada** ou **Do Holyrics** (essa volta à letra normal). Os slides continuam a ser os do Holyrics: trocar, voltar e
  esconder a letra é igual, e o retorno do palco não muda. Se a página do telão fechar ou travar, a letra do Holyrics
  volta sozinha em cerca de 3 segundos. Para voltar de vez à letra do Holyrics, desligue em **Ajustes › Imagem**.
- **QR da oferta com música**: com a arte do QR da oferta no telão, se começar uma música, a arte sobe e diminui e a
  letra vai embaixo, sobre o fundo da própria arte (precisa do Fundo com câmera ligado).
- **Telão vazio na palavra** (ligado de fábrica, precisa de duas telas): quando a pregação tem tema (dado em Frases
  ou percebido pela IA), o programa monta uma **arte com o tema**, sobre uma foto buscada para ele (fotos de licença
  livre). Sempre que não há nada no telão, aparece essa arte em vez da área de trabalho. Trocou o nome da pregação:
  a arte é refeita. Antes da arte ficar pronta (e se o vídeo de uma música não tocar), vai uma foto escura de culto, nunca o preto.
  A arte fica pronta por trás dos versículos e das frases: quando eles saem, ela já está lá, sem passar pelo preto. A
  **câmera** por trás só entra no louvor. **Fundo de um dia só** (ex.: a virada): salve a imagem 16:9 na pasta `data` do
  programa como `telao_vazio_2026-12-31.png` (ou `.jpg`); ela vale até as 6h do dia seguinte, no lugar da arte do tema. As fotos
  achadas também aparecem com mais frequência no fundo das artes das frases.

---

## 13. YouTube

**Ajustes › Transmissão › YouTube da live** (conecte uma vez, com a conta do canal). Depois, sozinho:

- **Título** no padrão do canal, com o tema da pregação assim que a IA souber
  ([seção 3](#3-domingo-sozinho-tudo-liga-a-live-começa-e-termina-sem-ninguém)).
- **Thumbnail da live**: o **nome do evento** (a linha do dia no modelo do título da live: *Manhã de Glória*, a
  conferência...) com a foto, assim que a foto existir. Na **ARCA 57** é o mesmo texto do título da live. A **frase de efeito da pregação** fica para a thumbnail do
  **corte da palavra**. A foto tirada da live perde as faixas pretas de cinema (não vira uma caixa).
- **Capa da live que varia sozinha**: se a igreja tem fotos em `data/capas_live`, a live já abre com uma capa feita
  delas, com o nome do culto e "Culto ao vivo, domingo 10h". São três estilos em rodízio (igreja em azul, igreja
  no escuro e dois momentos do pregador) e a foto usada descansa antes de voltar. Quando a mídia manda a
  foto pelo QR **"Foto da thumbnail"**, a capa é refeita com ela. Depois do culto, os dois melhores quadros da
  pregação entram no banco sozinhos (ficam os dos últimos 12 cultos). Para pôr fotos à mão: `pessoas` (uma pessoa,
  rosto visível) e `igreja` (o povo, deitada). Sem fotos, ou se a capa falhar, fica a
  thumbnail de sempre. Conferência e live preparada antes não mudam.
- **Thumbnail do corte**: frase de efeito da pregação + a foto que a mídia manda pelo QR **"Foto da thumbnail"**, no estilo
  das artes da igreja. Os olhos de quem está na foto ficam na linha de um terço de cima; quem olha para a direita
  fica do lado esquerdo (olhando para o texto) e vice-versa. O texto nunca passa da margem nem cobre o rosto.
  **Sem foto da mídia** (8 min de pregação sem ela), a thumbnail sai com um **quadro da live** em que o rosto do
  pregador aparece bem; se a foto chegar depois, ela substitui.
  Na página do QR **"Foto da thumbnail"**: **Tirar foto com guia** abre a câmera com os terços e o círculo onde
  ficam os olhos (⇄ troca o lado); **Modo retrato** deixa o fundo desfocado e a pessoa nítida. A foto ganha um
  leve RGB split e um dos **efeitos das fotos do culto** (rastro de luz, lente vintage, prisma) ou o
  **eco do rosto** (o rosto de novo, enorme e apagado, atrás do título), sorteado entre os que combinam com ela; se
  nenhum combina, um canto com prisma. No modo retrato, o fundo desfoca com a lente vintage. Vale também para a
  thumbnail dos cortes horizontais.
  A foto é **enquadrada no pregador** (sem as faixas pretas; plano aberto aproxima até 2x, com ele à esquerda,
  olhando para o texto) e **clareada pela curva**: o preto continua preto, o branco não estoura e só o terço de
  cima sobe, na medida do rosto. Na ARCA, a luz vermelha e verde do palco da arte cai sobre a pessoa.
- **Título da live**: o tema da pregação principal. A palavra da oferta antes dela não vira o tema.
- **Chat**: a frase aprovada vai ao chat da live uma vez.
- **Voltar na live (DVR)**: o programa liga o DVR da live antes de ela começar, para quem assiste poder voltar.
  Live que já entrou no ar sem DVR (só o quadradinho do "ao vivo" no player) não muda mais: o programa avisa, e a
  igreja liga em YouTube Studio › Transmitir › Configurações › **DVR** para as próximas.
- **Momentos**: os capítulos do culto na descrição, por tipo de momento: *Momento de adoração* (com a música), *Palavra* (com o tema), cada **leitura** com a referência (*"Leitura: Atos 16:21-26"*), cada **tópico** com os versículos citados nele, oferta, *Chamamento*, *Novos filhos*, *Oração da família* e outros que a IA reconhecer.
  O momento só entra se durar 3 min ou mais (a fala de segundos no meio da música não vira *Palavra*), a leitura
  no meio da palavra não abre outra *Palavra* e o culto inteiro vai para a IA (o *Pré-live* é só o antes do culto).
  A leitura acaba 20 s depois do último versículo lido: dali vem **Palavra (continuação)** (ou o mini tópico que
  começa ali), e não fica "Leitura" no resto da pregação.
  **Mini tópicos**: dentro da pregação, a IA lê o que está sendo dito e marca onde começa cada assunto, com um
  título curto (*"Testemunho e poder do Espírito"*, *"Ofício versus título na liderança"*), de 4 a 10, com 2 min
  ou mais entre eles. Também vão na descrição do corte da palavra.
- **Lives preparadas antes** (com título e thumbnail próprios): o programa não troca o título nem a thumbnail delas
  no dia, só usa a live.
- **Lives da ARCA 57** (título com "Arca", como "Manancial PMW - Arca 57", ou nas datas da conferência): a mídia
  manda a foto da palavra pelo QR **"Foto da thumbnail"** e a thumbnail sai no **design da ARCA** (pessoa recortada
  à esquerda com luz vermelha, ARCA57, o texto grande, a linha vermelha e o nome do pregador). A live, mesmo a
  preparada antes (o título dela continua o mesmo), leva a do evento; o corte da palavra leva o **mesmo texto do
  título do corte** (o tema: *"DEUS DERRUBA / PARA LEVANTAR"*), e acompanha se o tema mudar no meio da pregação.
- **Corte da palavra**: com a live no ar, o OBS grava (se ninguém já estava gravando). Quando a live acaba, a
  **pregação principal** (a mais longa, com 10 min ou mais; uma por live; se o programa foi reiniciado no meio
  dela, o tempo fechado não a parte em duas) vira um vídeo no canal. A **IA lê a transcrição** e marca só a
  palavra: a oferta, o louvor, os avisos, as cerimônias (comissionamento, ordenação, batismo, ceia), o apelo e a
  ministração ficam de fora (sem IA, vale o trecho mais longo). O vídeo sai com a
  **thumbnail com a frase da pregação** (sem ela, a da live), uma **intro** de ~25 s com as frases fortes da
  pregação (se a palavra for cortada de novo, a intro é refeita com **o mesmo texto**: só o visual muda), título com o **tema e o nome do pregador** e, na descrição, o link do culto completo e os
  tópicos com os mini tópicos. O fim do vídeo some no preto com o som abaixando (2,5 s), sem cortar seco. Na ARCA, o título sai como `{tema} | {pregador} - Arca 57`. Ajustes › Contagem e TV: **"Corte da
  palavra no YouTube"** (sim/não) e **"Título do corte"** (padrão `{tema} | {pregador}`; também `{data}`). Na
  primeira vez o programa baixa o ffmpeg (~140 MB). A gravação inteira fica na pasta de gravação do OBS.
- **Intro do corte da palavra**: o corte começa com uns 20 s no estilo trailer. A IA lê a pregação e monta o
  roteiro com as frases do próprio pregador: gancho, tensão, virada e, por último, a frase mais forte. Um **revisor**
  lê o roteiro como quem abriu o vídeo sem ter ouvido a pregação: a fala que não se entende sozinha ou é fraca sai e o
  roteiro é refeito (só com o que foi dito). Só entram falas do pregador do
  cartão: o rosto é conferido, e a fala de outra pessoa sai. Sem nenhum roteiro bom, o corte vai sem intro; se a IA não responder, tenta
  mais tarde. As pausas saem (só fica a fala). A legenda **muda de estilo de uma fala para outra** (2 ou 3 estilos por
  intro): atrás do pregador, uma palavra por vez, a frase inteira ou somando palavras. Tem música épica com a voz separada, riser, as transições dos cortes (film burn só com luz colorida, sem véu branco, rastro de luz e whoosh, também no B-roll), câmera que chega
  devagar, B-roll em toda intro, só do que ele está dizendo e escurecido quando é claro, para o texto
  branco se ler (com a chave do Pexels ou da Pixabay), e um cartão final com o tema e o nome
  do pregador sobre a textura do tema. Antes de entrar no vídeo, o programa confere a intro pronta (duração, som, imagem
  preta ou congelada). Ajustes › Contagem e TV: **"Intro no corte da palavra"** (sim/não). Sem nenhuma IA configurada, usa as
  frases fortes do telão (precisa de 2 ou mais inteiras).
  Se a intro falhar, o corte é feito de novo e tenta mais tarde; só sobe sem intro na última tentativa.
  Desde 28/12: as músicas que vêm com o programa têm lugar marcado (intro, corte forte, corte calmo); as da pasta da
  igreja, a intro escolhe pelas que têm mais grave e batida. Não repete a do vídeo anterior; a descrição leva um resumo curto da palavra e os links da igreja (`links` no arquivo da igreja), e os
  capítulos cobrem a pregação inteira.
  Desde 21/12: uma música só na intro inteira (o cartão do título volta na mesma música, sem trocar de faixa);
  o recorte do pregador atrás do texto segue a borda dele na imagem (sem contorno em degrau nem halo) e acompanha
  a mão e o microfone; os zooms (B-roll, fundo do cartão) não tremem; e uma cena nunca termina numa palavra
  como "uma", "de", "para" (a pausa dramática do pregador não corta a palavra seguinte).
  Letra da intro (27/12): a mesma composição das artes do versículo, com uma linha pequena sem serifa e a palavra forte
  enorme em serifa, em creme, com grão e um brilho leve. O destaque é só pelo tamanho, sem cor. O cartão do título segue igual.
  A palavra forte pode ganhar uma **distorção na ponta** (a letra escorre como num prisma, sem mexer na imagem): nasce
  fraca e cresce até a tela trocar. É sorteada por vídeo: em uns não aparece, em outros uma vez, no máximo duas. O grão
  da letra é leve, só dentro dela, e se mexe.
  Repertório da intro: cada uma sorteia, pelo rodízio (o que está
  há mais tempo sem sair; o novo primeiro), o zoom de salto dentro da frase (12% ou 30%) e a cor (normal, fria com
  granulação, película ou preto e branco que volta à cor na última frase). O fundo
  do cartão do título chega mais perto sem tremer nada.
  Quando um corte é refeito, o vídeo que tinha subido antes fica **não listado** no canal (não é apagado).
- **Cortes do culto** (Shorts e Reels: o mesmo vídeo vai para os dois): depois do corte da palavra, da mesma
  gravação do OBS, sai o **máximo de cortes bons** do louvor e da palavra principal, todos **verticais**, intercalados:
  - **Verticais** (20 a 60 s): os trechos mais fortes da palavra (as frases de efeito do culto e, com a chave do LLM,
    a escolha dele) e o refrão de cada música. Cor de cinema, sem as faixas pretas, e a legenda palavra por palavra no
    estilo da Poiema (Inter Display, e Instrument Serif itálica em Jesus, Deus, Senhor, Cristo, Espírito e reino; a
    palavra de destaque numa serifa itálica pesada em amarelo, vermelho ou verde-limão; cada letra entra borrada e
    fica nítida). Alternam **tela cheia** e **faixa** (o vídeo horizontal no meio da tela preta, a legenda do lado
    oposto ao rosto).
  - **Câmera**: segue o rosto como um operador, suave e sem tranco: fica parada enquanto a pessoa está perto do
    meio, antecipa quando ela anda e mantém o rosto sempre nos **70% do meio** da imagem. Na palavra, segue o
    **pregador** pelo rosto que a live aprendeu no culto (não o músico que estiver mais perto da câmera).
  - **Palavra, o trecho**: uma ideia completa, de 36 a 75 s antes da edição (os Shorts da Poiema vão de 13 a 76 s,
    mediana de 27 s). Começa onde a ideia começa (nunca em "e", "então", "mas", "isso" ou num resto de frase) e
    termina quando ela conclui: nunca logo depois de "olha como termina", "vou te explicar", numa pergunta sem a
    resposta ou num "E se...". O vídeo abre com um **gancho**: a frase mais forte ou polêmica (se ela não for a
    primeira, entra antes, e depois o trecho começa; no meio, essa frase não se repete). Se a frase de antes é só
    um pedaço que leva a ela ("Cristãos..." + "de um ano de convertido..."), o gancho começa nesse pedaço.
  - **O que nunca vira corte**: **oração** (o pregador falando com Deus: só a palavra vira corte), o **momento da
    oferta** (da chamada para ofertar até o fim da música que vem
    depois dela, quando a palavra começa), qualquer trecho que fale de oferta, dízimo ou semente, e **falas sobre
    o sistema, o som ou o telão** ("a IA nem sempre funciona", "cadê o banner"). A fila confere de novo cada
    corte antes de postar: o que cair nisso é cancelado (no YouTube fica privado e sem data).
  - Corte que dá erro ao ser feito é pulado e os outros do culto continuam. Corte **sem vaga** na semana volta
    para a agenda quando abrir um horário.
  - **Palavra, pelo Claude** (Ajustes › Contagem e TV › **"Cortes da palavra planejados pelo Claude"** = sim): no fim da live o
    programa escreve um pedido (a pregação em frases numeradas e as instruções) em `data/reels/AAAA-MM-DD/claude/` e
    os cortes esperam o plano do Claude por até 2 h (depois, saem pelo LLM do programa: Groq ou IA local). O Claude escolhe os cortes,
    o gancho, a frase de efeito, o telefone e o B-roll, e **corrige a transcrição** das frases usadas (a legenda sai
    com o texto certo, no tempo da voz). Dois jeitos de chegar ao Claude: um **agendamento do Claude** no PC (aos
    domingos, depois do culto, lê os pedidos pendentes e grava o plano; o programa confere de meia em meia hora e faz
    os vídeos), ou
    em Ajustes › Cortes, **"Copiar pedido para o Claude"**, colar no Claude e **"Colar o plano do Claude"**.
    **Na hora, sem colar** (0.3.195): com a chave do Claude em Ajustes › Transcrição › Chaves próprias › **Claude**
    (crie em console.anthropic.com › API Keys; cada culto gasta uns centavos), o pedido vai pela API assim que o
    culto termina e os cortes saem em minutos. Se a API falhar, tenta de novo de hora em hora (até 3 vezes). Os
    cortes da palavra incluem pelo menos um **momento** quando a pregação tiver: humor ou emoção
    (testemunho).
  - **Palavra, edição**: as pausas da fala são cortadas (corte seco, com um crossfade curto no som; cada palavra
    guarda 0,18 s antes e 0,22 s depois, para não comer o começo nem o "s" final; palavra cortada pela metade, como "Cri..." antes de "Cristo", sai da
    legenda e do áudio). O áudio de cada corte é **ouvido de novo** pelo Whisper local (no processador, se o modelo
    já estiver no PC): os cortes de pausa e a legenda seguem o tempo preciso de cada palavra (a transcrição ao vivo
    chega até 0,7 s atrasada e cortava o começo das palavras), e a **frase dita duas vezes seguidas** ("Nada de
    resto pra Ele. Nada de resto pra Ele.") fica uma vez só, porque no corte soa como o mesmo take repetido; a cada corte o take alterna entre
    mais perto e mais aberto; termina seco, sem fade (o fade deixava ouvir o começo da fala seguinte). Em metade dos
    cortes, a **frase de efeito** sai com **voz de telefone** ou com **reverb** (a voz ecoa, como num auditório, no
    silêncio da música); nunca numa frase qualquer. O louvor fica sem cortes,
    só a imagem do louvor.
  - **Palavra, roteiro**: cada corte tem abertura, meio e fim. Abre numa frase que vale sozinha (nunca no meio de um
    exemplo nem em "Quantos estão entendendo?"), pula o que só enche e acaba na conclusão. O "Amém?" e o "Vocês estão
    entendendo?" saem sozinhos do vídeo. A IA lê a pregação inteira, monta o roteiro só com o que o
    pregador disse e depois relê cada um como quem nunca ouviu a mensagem: o que não fecha é refeito uma vez ou não sai.
    Por isso os cortes levam alguns minutos a mais para ficar prontos, e num culto fraco podem sair menos.
  - **Tempo da montagem**: com placa NVIDIA, o recorte, o zoom e a cor são feitos nela, e renderizar leva
    cerca de metade do tempo (ouvir as palavras e separar a voz continuam no processador). Sem a placa, ou se ela falhar no meio, a montagem segue no processador, com a mesma imagem.
  - **Palavra, câmera**: de perto, a imagem acompanha o rosto com mais força, e a cabeça fica inteira no quadro (também
    na tela dividida). Quem fala sem pausa por mais de 6 s ganha uma troca de zoom. A plateia fica coberta por
    **B-roll do que está sendo dito**, um vídeo para cada coisa citada. Com o fundo escuro, a moldura é branca.
  - **Nome no corte**: o programa confere o rosto de quem fala em cada corte. Se não é o pregador do dia, o corte sai
    com o nome da outra pessoa (se for conhecida) ou sem nome.
  - **Palavra, legenda**: anda no tempo da voz (cada palavra aparece quando é dita, inteira em até 0,17 s) e cada
    bloco fecha no fim da frase. Como nos cortes da Zion e da Poiema, o formato **muda ao longo do vídeo** (nunca 3
    vezes o mesmo seguido): a palavra forte **gigante** em caixa alta condensada (bege), a **pilha** pequena/grande/
    pequena, a **escada** (a primeira palavra grande, o resto deslocado), a palavra **solta** em lugares diferentes da
    tela e o da Poiema (pequenas + a grande em serifa). As letras só se formam com animação na abertura e nas palavras grandes que
    ficam tempo na tela; o resto aparece seco. Blocos só de "querido", "entenda" ficam
    sem legenda, para respirar.
  - **Palavra, trilha** (dois de cada três cortes): a voz é separada do que estava tocando na igreja (modelo
    MDX-Net, baixado uma vez, ~65 MB), entra uma música de fundo calma, que **para seca na frase de efeito** (só a
    voz) e volta **outra música já num ponto animado** logo depois, com um riser antes e um boom (impact) na
    entrada. As duas músicas já entram na parte forte. Riser, boom e whoosh são **efeitos de verdade que vêm com o programa** (18 sons CC0 do Freesound, em `arte\efeitos`, com a origem de cada um no LEIA-ME de lá), alinhados pelo pico: o riser chega ao auge onde a música para, o boom bate quando a outra música entra e o whoosh passa no corte do gancho para o começo do trecho. Para usar efeitos próprios: Ajustes › Contagem e TV › **"Pasta dos efeitos sonoros dos cortes"** (o tipo sai do nome do arquivo ou da pasta: riser, boom, impact, hit, whoosh...). As músicas são **épicas e vêm com o programa** (8 trilhas CC0 do Freesound, em `arte\musicas`, com a origem de
    cada uma no LEIA-ME de lá). Para usar músicas próprias: Ajustes › Contagem e TV › **"Pasta das músicas de fundo dos cortes"**
    (vazia = as do programa); arquivo que não abre fica de fora. Atenção: música com direitos autorais pode ser
    reclamada pelo YouTube (o vídeo fica sem som ou sem monetização); use músicas que a igreja pode usar.
  - **Palavra, B-roll**: quando ele fala de algo que dá imagem (tempestade, mar, família...), entram 1 ou 2 vídeos
    curtos do **Pexels** ou da **Pixabay** (grátis, uso livre), escolhidos pela IA. Precisa da chave de um dos dois:
    crie em pexels.com/api ou pixabay.com/api/docs (a chave da Pixabay é a mesma para fotos e vídeos) e cole em
    Ajustes › Transcrição › Chaves próprias › **Pexels** ou **Pixabay**. Com as duas, o Pexels vem primeiro e a
    Pixabay cobre o que ele não achar. Sem nenhuma, sai sem B-roll.
  - **Louvor**: a legenda é a letra do telão **conferida com o que foi cantado** (a transcrição): se o detector errou
    o slide ou a música na hora, aquele trecho não vira corte. Aparece **só a linha que está sendo cantada**, na
    hora em que foi cantada. De perto, o louvor segue uma pessoa só até a
    câmera trocar; no plano aberto, fica parado no palco. O enquadramento do louvor nunca pega o canto de baixo à esquerda, onde fica a letra da
    própria live.
  - **Louvor quadrado:** com o estilo dos reels em "os dois", o louvor sai em 1080x1080: o som da música corrido, só
    **planos de perto** daquele momento do culto (oração, abraço, cabeça baixa) e **uma frase fixa** no meio, sem animação.
    Onde a câmera estava no plano aberto, entra um plano de perto de outro minuto da mesma ministração. A frase é escrita
    pela IA (ou vem de uma lista) e não precisa ser da letra. Se não houver planos de perto que cheguem, o corte
    sai na faixa, com a letra. Como todo louvor, só vai ao ar com o seu sim.
  - **Horizontais** (só com **"Também cortes horizontais no YouTube"** = sim em Ajustes › Contagem e TV; padrão não): trechos de 1
    a 5 min da palavra e as músicas inteiras (até 5 min), com thumbnail no modelo da live.
  - **Semana**: os cortes sobem **agendados** e o YouTube publica sozinho, um em cada horário a partir do dia seguinte (campo
    **"Horários das postagens"**, padrão `12:00, 19:00`), por 7 dias. A cota da API de cada igreja dá uns 5 envios
    por dia (o corte da palavra é um): o que não couber sobe no dia seguinte em que o programa estiver aberto (ele
    confere a fila de meia em meia hora). Mudou os horários (ex.: `12:00, 16:00, 19:00` para 3 por dia)? O que ainda
    não subiu é remarcado sozinho, na mesma ordem. Horário que passou com o PC desligado vai para o próximo livre.
  - **Conferência ARCA 57** (18, 19 e 20/12): os 2 primeiros cortes de cada culto da conferência saem **no mesmo
    dia**, meia hora depois de prontos e com meia hora entre eles, no YouTube e no teste do Instagram (que nesses
    dias vai até meia-noite, com 1 h entre um reel e outro); os outros seguem nos horários de sempre. Com
    "Cortes planejados pelo Claude", o plano é esperado só 40 min (fora da Arca, 2 h).
  - **Calendário da equipe** (página na internet, de qualquer lugar): em **Vão sair**, **Copiar link do calendário**. Mostra o
    que vai sair, o que passou da hora e o que já saiu, e tem botões para pôr no Google Agenda e no iPhone. Atualiza sozinho com o
    computador da igreja ligado; se ele ficar 12 h sem mandar notícia, a página avisa. Quem tem o link vê a agenda.
    Tocar na capa de um post que ainda vai sair abre o vídeo ali mesmo (uma cópia leve, apagada quando ele sai); os que já saíram
    abrem no Instagram ou no YouTube.
    **Copiar link de quem aprova** dá outro link, com os momentos do louvor que esperam e os botões **Aprovar** e **Recusar**. Mande
    só para quem decide. Dá para desfazer no primeiro minuto; depois o computador da igreja cumpre, como nos botões do programa.
  - **Artes no Pinterest** (desligado de fábrica; Ajustes › Contagem e TV › "Artes das frases aprovadas no Pinterest"): uma
    hora depois do fim do culto, a arte em pé de cada frase aprovada entra num RSS, e o Pinterest da igreja publica sozinho. Na conta
    comercial do Pinterest, uma vez: reivindicar o site e ligar o RSS a uma pasta. Frase descartada depois sai do RSS; o Pin já
    publicado se apaga no Pinterest.
  - Ajustes › **Cortes** › **Vão sair**: a agenda dos posts, por dia e em ordem, com a hora do YouTube e a situação em
    cada rede. Clique num post para ver o vídeo e o texto; **Anterior** e **Próximo** passam a agenda inteira. Ali também:
    **Copiar texto**, **Baixar vídeo** e **Não postar** (tira da agenda; se já subiu, fica privado no YouTube). Embaixo
    ficam os que estão **Sem data**, os que **Já saíram** e os que **Não vão ao ar**. No Instagram, o @ do pregador entra no texto
    na hora do envio. Ajustes › Contagem e TV: **"Cortes do culto"** (sim/não), **"Máximo de cortes por culto"** (padrão 12),
    **"Cortes do louvor"** (padrão não; até 6 momentos, 2 por música, fora do máximo;
    só vão ao ar os que você aprovar),
    **"Estilo dos reels"** (tela cheia, faixa ou os dois), **"Postar os cortes no YouTube ao longo da semana"**
    (padrão sim), **"Horários das postagens"**, **"Também cortes horizontais no YouTube"** (padrão não),
    **"Cortes da palavra planejados pelo Claude"** (padrão não), **"Música de fundo em parte dos cortes da
    palavra"** (padrão sim), **"Pasta das músicas de fundo dos cortes"** e
    **"B-roll do Pexels nos cortes da palavra"** (padrão sim). Arquivos em `data/reels/AAAA-MM-DD/`.
  - **Palavra que troca de fonte:** em todos os temas (menos o documentário), quando a palavra de destaque do corte aparece, ela troca
    de fonte bem rápido (a cada 2 quadros, por ~0,8 s, passando pelas 9 fontes dos cortes, do mesmo tamanho) e
    depois assenta no estilo do tema.
  - **Temas dos cortes da palavra** (Ajustes › Contagem e TV › **"Temas dos cortes da palavra"**, padrão `todos`: revezam;
    ou escreva só os que quer, ex. `lab, película`; `clássico` deixa como antes):
    **clássico** (o de sempre, faixa ou tela cheia); **lab** (preto e branco, legenda condensada em caixa alta ao
    lado da pessoa com a palavra forte em vermelho, a frase de efeito gigante em vermelho e, na saída do gancho, a
    ficha do pregador em letras pequenas nos cantos; o texto fica parado, ao lado da pessoa ou embaixo do queixo); **película** (legenda creme embaixo, em serifa nas
    palavras fortes, um trecho dentro de um quadro de filme Super 8, sem borda preta quando a página é branca, e film burns nas transições); **editorial**
    (claro, legenda branca em minúsculas justificada, letra a letra, a palavra forte maior em serifa, B-roll
    num quadro sobre o branco); **palavra** (uma palavra por vez, grande e com brilho, acima da cabeça);
    **dividido** (como o @deniolarajr: legenda branca pequena no meio da tela, 1 a 3 palavras como foram ditas;
    o B-roll entra na metade de cima e o pregador desce para a de baixo, em preto e branco com brilho; num trecho o
    vídeo vira um cartão de cantos redondos, com a câmera seguindo o rosto para a borda não cortar a cabeça; em metade desses cortes o pregador sobe um pouco e **a cabeça
    dele passa por cima do B-roll**, recortada do fundo, com a legenda no peito); **monocromo** (como o @nohnohman: preto e branco de
    contraste suave, legenda em CAIXA ALTA no meio, as palavras entrando uma a uma, empilhadas, a forte maior);
    **colunas** (como o @gustavocpaiva: cor natural, as palavras entram uma a uma alternando nas duas laterais,
    em volta do pregador); **documentário** (cor quente e escura; linhas pequenas em volta de uma palavra enorme, de vez em
    quando a linha pequena que já passou fica desfocada em cima da nova (nunca a palavra enorme), aspas grandes nos cantos da fala de alguém, a câmera sempre
    chegando devagar e três transições que pegam a legenda junto: a imagem corre de lado, estoura em luz quente ou passa
    como um rolo de filme cor de brasa). Cada palavra entra com um clique curtinho, bem abaixo da voz, e só algumas
    transições têm som. A **intro** também reveza entre o visual das artes do versículo e o documentário.
  - **Margem segura** (todos os temas): nenhuma legenda chega a menos de 130 px dos lados do vídeo, porque em celular alto o
    Instagram amplia o reel e corta um pedaço de cada lado. Texto que não cabe encolhe ou passa para a linha de baixo.
  - **Aspas e reticências na legenda** (todos os temas e a intro): quando o pregador conta o que alguém disse, a fala vai
    entre aspas (“não, precisa cortar”); as reticências só entram quando ele segura a frase de propósito e há mesmo uma
    pausa na voz (no máximo 2 por corte). Sem internet, as aspas saem por uma regra mais simples ("ele falou, ...").
  - **O corte acaba onde a frase acaba** (todos os temas): antes de cortar, o programa ouve de novo os segundos em volta do
    fim e confere o texto, a pausa, a última palavra esticada e o tom da voz. Se o pregador ia continuar ("é pra gerar...
    fruto"), o corte vai até o fim da frase; se ela não fecha por perto, volta para a última que fechou.
  - **Palavra ouvida errado na legenda** (todos os temas): quando a escuta ao vivo e a precisa discordam numa palavra
    parecida ("gerir" e "gerar"), fica a que faz sentido na frase.
  - **Música de cada tema:** dentro da "Pasta das músicas de fundo dos cortes" (ou de `arte/musicas`), uma
    subpasta com o nome do tema (`monocromo`, `dividido`, `colunas`, `lab`...) vale só para os cortes daquele tema;
    sem ela, o tema usa as músicas de sempre. Use só músicas que a igreja pode usar (compradas ou livres).
  - **Film burns:** se o PC tiver a pasta **"Film Burns"** (na Área de trabalho ou em Downloads, com os
    `Filmburn N (Screen).mov` e o `Filmgate ... (Multiply).mov`), o programa prepara tudo sozinho em
    `data/overlays/` na primeira vez e usa os film burns nas transições (no lugar do flash) e o quadro de película.
    Outra pasta: `python -m culto_copilot.reels_temas preparar "C:\caminho\da\pasta"`.
  - **Versículo no telão e pregador fora da imagem:** quando o versículo está no ar (painel da Bíblia na metade
    esquerda da live), o corte vertical fica em tela cheia e o enquadramento não usa aquela parte. O enquadramento
    segue o rosto e, no plano aberto (pregador de costas, de perfil, longe), o corpo de quem está em pé no palco
    (modelo de pessoas, baixado uma vez, ~170 MB). Pregador colado na borda da imagem da câmera: o recorte
    nunca sai da imagem (não sobra faixa preta) e, enquanto ele fica ali, entra B-roll por cima; se o rosto some
    ali (de perfil), o corte segue o movimento perto de onde ele estava (não pula para a mesa ou outra coisa no
    meio do palco). Plano aberto sem ninguém confiável (a câmera de trás, só a
    plateia): a imagem inteira numa faixa, sem zoom. Se ninguém aparece por 1,2 s ou mais, entra B-roll por cima
    desse trecho, só quando se fala ali de algo com imagem clara (mar, céu, semente...).
  - **Louvor, você escolhe:** o programa não sabe dizer se um momento cantado foi bom. Ele sugere até 6, e nenhum vai
    ao YouTube nem ao Instagram sem o seu sim. Em Ajustes › **Cortes** › **Louvor: escolha os bons**, abra o vídeo e
    toque em **Aprovar** (entra no próximo horário livre) ou **Não é bom**; o seguinte já abre. Para mudar o som
    antes (mais voz, menos banda, menos grave, mais brilho, a mix nova do REAPER...), peça ao Claude no PC: a voz
    e a banda de cada corte ficam guardadas em `data/reels/AAAA-MM-DD/_mix/` e só o som do corte é refeito
    (`python -m culto_copilot.mix_louvor remixar ...`; `gerar AAAA-MM-DD` faz os cortes do louvor de um culto
    que já foi cortado sem eles).
  - **Imagem rasgada:** quando a câmera e a captura estão em taxas de quadros diferentes, uma faixa da imagem chega
    um quadro antes do resto e a imagem "rasga" no movimento (na live de 29/11, 20 a 35% dos quadros). Os cortes saem
    consertados: a faixa adiantada é refeita no meio do caminho entre os quadros. Durante a live, com o OBS gravando,
    o programa mede a gravação a cada 5 minutos e avisa no celular se passar de 5% ("Imagem rasgando na live"). O
    conserto de verdade é deixar a câmera e a placa de captura na mesma taxa de quadros do OBS.
  - **Efeitos da igreja, nos cortes e na intro (22/12):** ponha a sua biblioteca em `data\efeitos` (ou na "Pasta dos
    efeitos sonoros dos cortes"), com as pastas como vieram (Hits, Whooshes, Risers...). O programa ouve cada arquivo
    uma vez e guarda na `ficha.json` onde o som começa, **onde é o impacto**, onde acaba, o grave e o brilho. Na
    montagem a subida toca antes e o **impacto cai no quadro do corte**; nenhum som repete no mesmo vídeo. Com sons
    de todos os tipos, os do programa não entram.
  - **Efeitos dos cortes:** com poucos efeitos na pasta, eles somam com os do programa, por tipo.
    Só entram os impacts com bastante grave e os risers de ruído (prato, uplifter): efeito com nota musical
    brigava com o tom da música de fundo. O riser ficou 3 dB mais baixo.
    Todo whoosh da pasta passa por um filtro que tira o agudo.
  - **Edição (30/11):** cada take parado ganha um zoom leve (entrando ou saindo) e a última frase do vídeo um zoom in
    de ênfase; toda transição (troca de take e de B-roll) tem um whoosh grave, com sub e sem agudo (os whooshes são
    escolhidos pelo grave e passam por um filtro); o B-roll vem sempre em par (dois vídeos seguidos da mesma busca,
    nunca um sozinho), puxado só um pouco para a cor da live; o LUT da live entra bem fraco no B-roll (25%: inteiro,
    estragava a imagem). Regras do B-roll: nunca cachorro, gato, inseto, igreja ou imagem de COVID; vídeo que começa escuro fica de fora; um zoom in leve em cada vídeo; o par entra e sai junto com a
    troca de take mais perto (sem dois cortes seguidos); e o vídeo achado precisa ter o assunto da busca
    e mais uma palavra dela (senão vem coisa nada a ver, como um ônibus para "pessoas de mãos dadas"); a palavra gigante da legenda
    fica com margem das bordas.
  - **Pausas e fim (30/11):** as pausas são medidas também pelo som (a escuta esticava as palavras por cima delas e
    sobrava 1-1,5 s de silêncio); o fim tem meio segundo de imagem com a voz já calada (a última palavra não corta) e
    a música fecha num low-pass nos 2 s finais. Cada transição tem o whoosh com o sub de um boom por baixo. O gancho pode
    ser a frase em preto e branco com eco. B-roll que precisaria ser ampliado demais (um 720p deitado num reel em pé)
    fica de fora; o B-roll entra e sai no mesmo quadro do corte da câmera.
  - **Transições e intro (01/12):** em todo corte dos reels e da intro entra o *timeshift*: só as altas luzes ganham
    um rastro vertical (para cima num corte, para baixo no seguinte) por uns 4 quadros. O flash é o do DaVinci do
    operador: a imagem lava (sombras e meios sobem, o branco não estoura) a ~30%, de ~0,3 s antes do corte a ~1 s
    depois; não há mais quadro branco. Na intro da pregação, o flash, o B-roll (com zoom in) e a legenda respeitam
    as barras pretas da live; frase que é só pedido ao povo ("se coloque de pé", "fechem os olhos") não entra; a
    leitura do texto logo antes da pregação entra no vídeo; e programa fechado com a live no ar não perde mais a
    pregação (ela sai quando o programa abrir, sem repetir a que já está no canal).
  - **Palavra fora do texto:** a palavra que a correção tira do texto (um "Porque" no começo do gancho, um nome, um
    gaguejo) sai também do áudio. Duas frases iguais que mudam só no fim ("precisa ser anunciado" / "precisa ser
    alcançado") não contam mais como repetição.
  - **Som da mix do REAPER:** quando existe a mix do culto feita no REAPER (MixCopilot), os cortes usam o som dela no
    lugar do som cru da gravação do OBS. O programa acha cada corte dentro da mix pela forma do som (não precisa
    começar junto com a gravação) e acompanha o escorregar do relógio entre os dois. Procura na pasta de
    **"Pasta (ou arquivo WAV) da mix do REAPER"** ou, vazia, em `C:\Multitracks\AAAA-MM-DD*` e nas gravações do
    MixCopilot: um WAV com "mix" ou "master" no nome. Sem mix, fica o som da gravação.
    Com o multitrack na mesma pasta, a palavra usa o **microfone de quem fala** (voz limpa, sem a banda) e o louvor
    usa a mix com os **microfones de voz por cima** (o vocal à frente).
  - Todos os cortes da palavra têm música de fundo (volume constante, até o fim). O **gancho** (ou a primeira frase)
    tem a legenda amarela e maior e abre com uma batida; cada pedaço começa no ataque da voz. No louvor, a legenda
    acompanha cada palavra cantada e a câmera fica na mesma pessoa.
  - A gravação do OBS liga se o corte da palavra **ou** os cortes estiverem ligados, e sempre para quando a live
    acaba.
  - O projeto do Google da igreja precisa estar **verificado** pelo YouTube para os vídeos enviados pela API
    ficarem públicos (projeto não verificado: o YouTube trava como privado). Se o corte da palavra já aparece
    público no canal, está verificado.
  - **Instagram** (**Ajustes › Transmissão › Instagram dos cortes**): com a conta conectada, os cortes verticais
    sobem no Instagram com o programa aberto (a API do Instagram não agenda: o que passou com o PC desligado sobe
    quando ele abrir). Como **reel de teste**, não esperam o horário do Shorts: saem no ritmo do Instagram, até
    **4 por dia com 3 h entre um e outro** (Ajustes › Contagem e TV › "Reels de teste por dia no Instagram" e "Horas entre um reel
    de teste e outro"; o Instagram não diz o limite, e passar dele trava os testes da conta por mais de um dia). Para ter
    hora marcada, preencher **"Horários dos reels de teste no Instagram"** (ex.: `9:30, 12:30, 17:30, 20:30`): sai um em cada
    horário, ou quando o PC ligar; vazio, vale só o intervalo. O
    YouTube continua aos poucos, nos horários dele. Fora do teste, o Instagram segue o horário do Shorts. Saem como **reel de teste**: primeiro só para quem não
    segue; o que **for bem no teste o Instagram leva sozinho para os seguidores** (desde a 0.3.195; Ajustes › Contagem e TV ›
    **"Reel de teste que for bem vai sozinho para os seguidores"** = `manual` volta ao antigo: abrir o reel no app e tocar em **Compartilhar com
    seguidores**). É o mesmo post, então as views do
    teste continuam, e ele aparece na grade do perfil. O programa não posta de novo. Quem preferir uma cópia só na aba
    Reels, fora da grade e com o pedido de colaboração ao pregador, põe o número de dias em Ajustes › Contagem e TV ›
    "Postar uma cópia do reel de teste no perfil depois de quantos dias" (padrão `0`, desligado): a cópia começa do zero
    em views, e com ela ligada o Instagram não libera o teste sozinho. Reel de teste só sai **das 9 às 22 h**. Se um reel sair para os seguidores em vez de
    teste, o programa **para de postar** no Instagram, avisa no celular e o botão vira **Ver aviso**; na página do
    Instagram dos cortes, **Voltar a postar** retoma. **Nada repetido:** o Instagram corta o alcance do reel de teste que
    se parece com outro já postado. Ao cortar, um corte não leva a fala que outro já tem; e o que ainda assim repetir
    mais de 1 segundo de um reel já postado **não vai ao Instagram** (a lista dos cortes diz qual ele repete). Os
    **pregadores alternam**: vai primeiro o corte de quem saiu há mais tempo, depois o do culto e o do visual que saíram
    há mais tempo. **Teste A/B** (desligado de fábrica desde 28/12/2026, porque a segunda versão é o mesmo vídeo; liga em
    Ajustes › Contagem e TV › "Teste A/B no Instagram"; a versão B sai espelhada quando a câmera
    está de lado e não há texto na imagem): um corte da palavra
    por culto sai em duas versões, a A abrindo no gancho e a B começando direto (o resto igual); as duas sobem juntas
    como teste (a B só aparece no Instagram, não no Shorts). Ganha quem perde menos gente nos 3 primeiros segundos;
    com 3 testes medidos e o gancho perdendo em 2 de cada 3, os outros cortes da palavra passam a **começar direto**
    sozinhos (o par A/B continua, para medir). **Resumo da semana:** segunda-feira depois das 10 h chega no celular
    o melhor e o pior reel medido na semana, quantos pulam nos 3 primeiros segundos (contra a semana anterior) e o
    resultado do A/B. **O que os reels ensinam:** o programa guarda a primeira frase de cada corte e mostra ao gerador as
    que mais seguraram e as que mais perderam gente nos 3 primeiros segundos; cena do dia a dia segura mais que frase
    abstrata. **Com o programa fechado** a fila continua: o Windows roda a tarefa **"Culto Copilot -
    cortes"** a cada 15 min (sobe os reels, pede as métricas, manda os avisos); ela é criada ao abrir o programa e
    apagada se os cortes forem desligados. O programa também não fecha sozinho no meio de um corte. Os cortes em **faixa** vão **deitados** para o Instagram (só a faixa, sem o preto em
    cima e embaixo; a legenda fica ao lado da pessoa); no Shorts continuam em pé. **3 e 7 dias**
    depois, o programa guarda os números de cada reel (views, alcance, quanto do vídeo assistem, quantos pulam nos 3
    primeiros segundos, compartilhamentos, salvamentos e comentários, e as views do mesmo corte no Shorts) e refaz
    `data/reels/relatorio.md`: os testes A/B, a lista do melhor para o pior e as médias por gancho, música,
    estilo, tipo, tamanho e horário. **Reel de teste:** o vídeo vai para o Instagram por um link do servidor da igreja, apagado depois de
    publicar; enviado direto, a Meta ignora o modo teste e o corte sai no perfil (30/11/2026). Corte que já
    está na conta (postado por outro PC) não sobe de novo.
    Para conectar: a conta do Instagram precisa ser **profissional** (Criador ou
    Empresa) e estar ligada à página da igreja no Facebook. No **developers.facebook.com**, crie um app com o caso de
    uso **Gerenciar mensagens e conteúdo no Instagram** e, em Personalizar › **Configuração da API com login do
    Facebook**, adicione as permissões de conteúdo (e a **instagram_manage_insights** em Permissões e recursos). Em
    **Ferramentas › Explorador da Graph API**, marque instagram_basic, instagram_content_publish,
    instagram_manage_insights, pages_show_list, pages_read_engagement e business_management, clique em **Generate
    Access Token** e marque a página e o Instagram da igreja. No **Depurador de token de acesso**, clique em
    **Estender token de acesso** e cole o token novo na página que o botão do programa abre (ele troca pelo token da
    página, que não vence). Com portfólio empresarial, o token da "Configuração da API com login unificado" também
    serve. A Meta corta o acesso 90 dias depois de gerar o token: duas semanas antes, o celular
    avisa e o botão em Ajustes vira **Reconectar** (gere um token novo e cole de novo). Ajustes › Contagem e TV: **"Postar os cortes no
    Instagram ao longo da semana"**, **"Postar no Instagram como reel de teste"** (padrão sim nos dois) e **"Teste A/B no Instagram"** (padrão não). **Pregador como colaborador:** em **Ajustes › Contagem e TV › "Instagram dos pregadores"**, um por linha
    `Nome do pregador: @usuario` (o nome igual ao do pregador do culto; maiúsculas e acentos não importam). O corte da
    palavra sai com `Palavra: @usuario` na legenda e o pregador **marcado no vídeo** (também no reel de teste); o que
    vai direto para o feed leva também o **pedido de colaboração** (no teste não: o reel apareceria para os
    seguidores do pregador). Corte de outra pessoa (um convidado, um missionário) marca **ela**, se o nome estiver na
    lista. **Depois de liberar:** quando você leva um reel de teste aos seguidores
    (**Compartilhar com seguidores** no app), o Copilot percebe em até 1 hora e avisa no celular qual @ convidar:
    no app do Instagram, abra o reel › **⋯ › Editar › Marcar pessoas › Convidar colaborador**. (A API do Instagram
    não deixa o programa pôr o colaborador num reel já publicado.) **Pregador pelo rosto:** com a live automática
    olhando a câmera do púlpito, o rosto do pregador do dia fica guardado junto do @ que você escolheu no culto; nos
    próximos cultos o @ vem pelo rosto, mesmo sem escolher o pregador (ou se a escolha ficou errada). Sem rosto
    conhecido, vale o pregador escolhido, como antes.
    **O nome também vem pelo rosto:** durante a pregação, com o campo **Pregador** (aba Arte) vazio, o programa olha a
    câmera do púlpito e escreve sozinho o nome de quem já conhece (o que você escreve vale sempre). Não conhece? Chega
    no celular *"Quem está pregando?"*: escreva o nome uma vez e no próximo culto ele reconhece. Corte que ficou sem o
    nome recebe o do rosto antes de ser postado, e no Instagram, sem o @ na lista, sai `Palavra: Nome`.
    O pregador precisa **aceitar o convite** no app do Instagram para o reel aparecer no perfil dele, e a conta dele
    precisa ser **pública**. Se o Instagram recusar (conta privada, @ errado), o reel sai sem o colaborador e o aviso
    fica no registro do programa.

---

## 14. Fotos do culto

**Ajustes › Fotos**: a mídia só coloca o cartão da câmera no computador. As fotos são editadas
sozinhas, as tremidas ficam de fora, e no fim do culto aparece o QR **"Ache suas fotos"**: a pessoa manda uma
selfie e recebe as fotos em que aparece.

- **Edição igual à do Lightroom**: o Copilot aprendeu o estilo da igreja (luz, contraste, cores, nitidez e grão) com fotos
  editadas no Lightroom. Um **rosto que ficou no escuro** (boné, cabeça baixa) ganha uma máscara só dele, que clareia de leve.
- **Parede sempre preta**: quando a luz deixa a parede preta cinza, só ela escurece; pele, roupas claras e letreiros
  ficam como estão.
- **Pele natural**: quando a luz quente do palco deixa a pele alaranjada demais, só a pele perde o excesso de cor; as
  bandeiras, as roupas e a luz do palco ficam como estão. No fim ele confere o rosto principal: se a pele continuar com
  cor de luz (azul, verde, roxa), a foto sai em preto e branco.
- **Foto borrada fica de fora**: vale a pessoa do **centro** da foto, no rosto e no corpo. Se só quem está ao lado ou no
  fundo saiu borrado, a foto fica. As que saem continuam guardadas nos originais.
- **Fotos com efeito**: o Copilot escolhe sozinho as fotos que combinam (no máximo 1 em cada 3, sem repetir a mesma cena).
  A foto escolhida ganha também uma versão extra na pasta
  **"Com efeito"**, dentro da pasta do dia. Os efeitos se revezam, e cada um só entra em foto que combina com ele:
  **rastro de luz** (as lâmpadas do fundo viram riscos soltos, por trás das pessoas, como em longa exposição com a câmera na mão),
  **lente vintage** (o fundo desfoca e gira em volta da pessoa, como na Helios 44)
  quando há luzes ou cores atrás (ele mede a **distância** de cada coisa: quem está atrás da pessoa principal também desfoca), ou **prisma**: anéis de luz em volta da pessoa, ou só num canto da foto,
  que entorta de leve e abre as cores (só em canto escuro e vazio, nunca em cima de gente). Todas levam um **brilho de filme** em volta do branco e das luzes. A cada 12 fotos, no
  máximo, sai também uma **dupla exposição**: um close em cima e uma cena aberta do mesmo culto entrando por baixo.
  A foto normal continua lá, e as cópias com efeito também vão para a galeria do QR; quem procura pela selfie recebe as duas.

---

## 15. Celular e tablet

Um QR só (ícone de celular na Operação › **Celular: painel e avisos**), com o sistema ligado e o celular no
**mesmo Wi-Fi**:

1. Aponte a câmera do celular: abre o **painel do operador** (aceitar sugestões, aprovar frases, trocar slides).
   O QR abre pelo número do computador na rede (funciona em qualquer roteador) e o painel passa sozinho para o
   endereço seguro quando a rede deixa (é ele que liga os avisos e o microfone).
2. Toque na **bolinha** em cima, na logo: **verde** = avisos ligados neste celular (sistema ligou e desligou, live
   no ar, câmera no ar, erros, arte pronta); **cinza** = desligados; **vermelha** = bloqueados (libere as
   notificações do site nas configurações do celular). Dá para ligar ou desligar a qualquer momento.
3. No menu do navegador, **Adicionar à tela inicial**: o painel vira um app com ícone. No iPhone, os avisos só
   funcionam pelo ícone da tela inicial.

Os avisos chegam mesmo com o painel fechado.

**Aba Arte:** as aprovadas e as já exibidas ficam sempre à vista, dois quadros por linha. Tocar na imagem (▶ laranja) exibe.
A arte que está no telão ganha a borda vermelha **NO AR**, e o sinal vira ■: tocar de novo tira do telão. Embaixo: baixar, editar e
descartar. As descartadas vêm logo depois.

**Aba Cortes:** os vídeos que **vão sair** e os que **já saíram**. Toque em um para ver, **Baixar vídeo** ou **Copiar
legenda**. Os cortes ficam prontos depois do culto, com o painel já fechado: no fim da aba, toque em **Abrir a página só
dos cortes** e guarde essa página na tela de início. Ela abre a qualquer hora na rede da igreja, com o computador ligado e
o Copilot aberto (pode estar minimizado). Os cortes que esperam aprovação não aparecem ali.

**O que dá para fazer pelo celular durante o culto:**

- **Contagem**: a faixa em cima mostra quanto falta. Toque nela para **+2**, **+5**, **+10** ou voltar ao horário.
- **Esconder a letra** (ou o versículo): fica só o fundo no telão. O botão vira **Mostrar a letra**, que traz de volta.
  O mesmo botão está no PC, em Louvor e em Bíblia.
- **Vídeo no telão** (aba **Arte**): com um vídeo tocando, aparecem o tempo, os botões de voltar 10 s, pausar e avançar
  10 s, e **Tirar do telão**. A **Playlist do Holyrics** também fica nessa aba.
- **Buscar frases agora** (aba **Arte**): procura frases na pregação sem esperar.
- **QR Codes para outras pessoas**: o ícone no alto da galeria mostra os códigos do telão (enviar fotos e vídeos), da thumbnail, das
  fotos e dos stories ([Gravar stories](#gravar-stories-com-o-som-da-mesa)). O código que controla o culto só aparece no PC.
- **Lupa** (buscar outra música): fica ao lado de **Próximo**, mesmo sem nenhuma letra no telão
  (sem nada no telão, **Anterior** e **Próximo** somem). Escreva o título ou **um trecho da letra**; erro de
  escrita não atrapalha, e também dá para descrever a música. Se a música não estiver aí, o programa **pesquisa na internet** sozinho (rodinha
  “Pesquisando essa música…”); para ver mais opções, arraste a lista até o fim. Pode fechar a busca: quando achar, a
  lupa ganha um **!**. As que têm a **setinha de baixar** no canto ainda não estão aí: toque para baixar, e ela fica
  guardada. No PC a lupa faz o mesmo.

**Aparelhos conectados**: na janela do QR Code, no PC, a lista mostra cada aparelho e a última coisa que ele fez.
**Desconectar** tira o aparelho na hora; ele só volta lendo o QR Code de novo.

**Oferta na mão** (na galeria da aba **Arte**, no celular e no PC): o segundo quadro é a arte da oferta, e o botão
**Oferta** a põe no telão e a barra na live (OBS). No ar, o quadro fica com a borda vermelha e o botão vira **Tirar
oferta**, que tira dos dois na hora. Ela **sai sozinha**, como na automática, depois de 5 min sem ninguém falar de
oferta. Tirada no botão, a fala não põe de volta por 10 min.
**Letra ou versículo com a oferta no ar:** no telão, a arte do QR diminui e sobe, e a letra ou o versículo entra embaixo
(precisa do fundo com câmera ligado). Na live, a barra vai para o canto de baixo; com versículo, fica só o QR.
**Galeria:** o quadro inteiro é o botão: o sinal laranja (▶) mostra no telão (vídeo, também na live), o vermelho (■) tira.
**Artes prontas e decretos da virada:** ao lado da oferta, na galeria, ficam as artes feitas por pessoas (pasta
`data/artes_prontas`) e o botão **Decretos da virada**, com um quadro para cada decreto e o do tema do ano (borrado, para
não estragar a surpresa). Servem para pôr na mão se o automático falhar. Slides de exemplo só
aparecem no teste.
**Som dos vídeos pela mesa:** nas duas listas de saída de som (Exibição e "Saída de som da projeção"), as saídas da mesa
ligada neste computador aparecem primeiro, como "Mesa de som · USB 21/22". Na mesa, os canais do vídeo precisam receber
essa volta USB. Os fogos da virada saem pela saída escolhida na Exibição.

### PA automático (mesa Soundcraft Ui24R)

Na palavra, a **banda baixa no PA** e volta sozinha no louvor, pela rede, direto na mesa (sem outro programa).
Ajustes › Contagem e TV › **"PA automático"** = sim, **"Endereço da mesa"** (ex.: `192.168.0.50`) e **"Quanto a banda baixa"**
(padrão 6 dB). Vale a partir do próximo culto aberto.

- Quem decide é o Copilot: com **30 s de palavra firme** (pregação ou leitura, sem música) a banda desce em 2 s;
  assim que volta a ter música, ela sobe em 3 s. No replay do culto de 20/12 a banda ficou baixa em 85% da palavra
  e **nunca** com letra de música no telão.
- Só os **faders dos instrumentos**, pelo nome do canal na mesa (bumbo, caixa, HH, tons, pratos, baixo, guitarra,
  violão, teclado/keys). Nunca voz, microfone, pad/FX, ambiência, master, mute, EQ ou fones (os fones da Ui24R
  saem antes do fader, não mudam).
- **Só abaixa** e nunca passa da mix do operador. No louvor, o que o operador mexe vira a mix de base.
- **O operador manda**: mexeu num fader com a banda baixa, aquele canal fica com ele. Trocou o snapshot, nada
  volta e o automático só age de novo depois de uma música.
- O programa fecha com a banda baixa: devolve a mix antes de sair. Se ele cair, devolve ao abrir de novo.
- Para desligar na hora: Ajustes › Contagem e TV › "PA automático" = não (ou fechar o programa: a banda volta).

### Celular como microfone (reserva se o som der problema)

1. No painel do celular, toque no **microfone** (ao lado da bolinha) e permita o microfone. Ele fica **verde**:
   o celular já está mandando o áudio ao computador, pronto para a troca. Fica ligado até tocar de novo e volta
   sozinho ao reabrir o painel.
2. Se o som da mesa der problema: no próprio celular, **segure para usar este celular como som** (ou, no programa,
   **Operação › entrada de áudio › Celular (microfone remoto)**). A troca é na hora, sem parar o culto. No celular o
   microfone fica **vermelho** = é a entrada do culto.
3. Som da mesa de volta: **Voltar para a mesa de som**, no celular, ou a entrada de antes no programa. O próximo culto
   sempre começa na mesa.

Cuidados: deixe a **tela do celular acesa com o painel na frente** (o celular corta o microfone de apps em
segundo plano); carregador ligado; perto de quem fala ou da caixa de som. Abra pelo QR (endereço seguro): pelo
endereço comum o celular não libera o microfone. Amarelo = microfone ligado, mas sem conexão com o computador
(Wi-Fi ou sistema desligado); volta sozinho.

---

### Gravar stories com o som da mesa

Para a equipe de mídia, sem instalar nada. Na janela do QR Code, aba **Stories** (ou nos QR Codes do painel do celular):

1. Leia o código no Wi-Fi da igreja, com o sistema ligado, e toque em **Abrir a câmera** (permita câmera e microfone).
2. Espere aparecer **Som da mesa** em cima e grave em pé, até 3 minutos. Sem a mesa, vai o som do próprio celular. Quando
   a mesa entra pelo REAPER, o som é o que o OBS usa na live.
3. Ao parar, aparece o texto do que foi dito. Toque na primeira e na última palavra de um trecho e escolha **Tirar** ou
   **Deixar só isto**. Palavra riscada volta com um toque. O botão no meio do vídeo toca já com os cortes.
4. **Mesa** ou **Celular** escolhe o som. **Gerar vídeo** leva o tempo do próprio vídeo: deixe a tela aberta. Depois,
   **Compartilhar** (Instagram, WhatsApp) ou **Salvar no celular**.

**Cortar um vídeo da galeria** faz o mesmo corte pelo texto com um vídeo já gravado.

### Versículo em PNG para a mídia

Na aba **Cortes** do celular, o link **"Fazer um versículo em PNG"** abre uma página que também funciona com o culto
fechado, na rede da igreja e com o computador ligado:

1. Escolha livro, capítulo e verso (até 4 versos seguidos).
2. Escolha a arte: **Altar** (linhas pequenas e a palavra forte enorme), **Cartaz** (tudo em caixa alta, cada linha de um
   tamanho), **Número** (capítulo e verso gigantes) ou **Faixa** (embaixo, para pôr em cima de vídeo).
3. Escolha o formato (**Vídeo** 1920×1080, **Story** 1080×1920 ou **Post** 1080×1350) e a letra clara ou escura.
4. Toque nas palavras que devem sair maiores. Sem nenhuma marcada, a arte escolhe.
5. **Baixar PNG**: sai sem fundo, pronto para pôr em cima de foto e vídeo. O texto é o da Bíblia Livre (Almeida atualizada).

## 16. Transcrição e IA pela internet

**Ajustes › Transcrição › Pela internet**: a transcrição e a IA rodam pela internet e o computador fica
de reserva (sem internet, volta sozinho para o local).

1. Chave do **Groq** (grátis): **Abrir o site do Groq** › entre › **API Keys › Create API Key** › copie (começa com
   `gsk_`) › cole em **Chave do Groq** › **Salvar** (fica "configurada ✓").
2. Opcional: chave do **Deepgram** (crédito grátis). Em computador com placa de vídeo liga o **modo misto**: a
   pregação vai para o Deepgram (o texto e os versículos chegam antes) e o louvor fica na placa, que ouve melhor o
   canto. Precisa do microfone da pregação num canal próprio da mesa, separado do louvor. Se a internet ou o Deepgram
   falharem, a placa assume a pregação na hora e relê o que faltou. Em computador sem placa, ele é a transcrição
   principal. Com o modo online desligado nos Ajustes, nada vai para a internet.

As chaves ficam só neste computador.

---

## 17. Relatar um problema ou pedir uma melhoria

**Antes, tente a Ajuda com IA** (botão **Ajuda** na barra lateral ou **Ajustes › Geral › Ajuda com IA**): escreva a dúvida e
escolha ChatGPT, Claude, Perplexity ou Gemini. A IA abre no navegador já com este manual e a regra de responder só
por ele. No Gemini, o texto vai copiado: cole com Ctrl+V. Se a IA não achar a resposta, ela pede para você relatar.

Botão **Relatar** (barra lateral ou **Ajustes › Geral › Problema ou ideia**):

1. Escolha **Algo deu errado** ou **Tenho uma ideia** e escreva o que aconteceu (ou a ideia).
2. **Apontar na tela**: clique no lugar do programa que deu problema (um botão, um texto…). Ele fica marcado no
   relato.
3. Marque em que cultos vocês usam o programa.
4. **Enviar**. Os registros de hoje vão junto (sem senhas nem chaves), para achar o erro. O relato fica guardado no
   computador e chega a quem cuida do programa.

---

## 18. Quando algo dá errado

### Autoconserto

Durante o culto o programa tenta consertar sozinho o que parou. O que ele está fazendo aparece no PC, em cima da
**Operação**; no celular não aparece nada. Se não der certo, ele para de tentar e avisa ali mesmo o que conferir.

| O que parou | O que ele faz |
|---|---|
| Câmera sem imagem por 10 s | Desliga e liga a fonte no OBS, até 3 vezes; depois tenta a cada 2 min. |
| Som mudo por 1 min (no louvor ou na palavra) | Abre a entrada de novo, depois a última que funcionou; depois tenta a cada 5 min. Nunca passa para o celular sozinho. |
| Fala há 90 s e nada escrito | Religa a transcrição, depois troca de serviço; depois tenta a cada 5 min. |
| Holyrics fechou | Abre de novo, até 2 vezes. |
| OBS fechou antes da live | Abre de novo, até 2 vezes. |
| O sistema parou sozinho | Liga de novo no mesmo culto, até 2 vezes em 10 min. |
| Internet caiu | Só avisa. |
| Disco com menos de 15 GB livres, ou memória com menos de 3 GB | Só avisa, no PC e no celular. |

Três consertos interrompem alguma coisa, então avisam **30 segundos antes**, com um botão para não fazer:

| O que parou | O que ele faz | Botão |
|---|---|---|
| Holyrics aberto, mas travado há 1 min | Fecha pelo X (nunca à força) e abre de novo, 1 vez por culto. | **Esperar** |
| A live caiu | Espera 20 s e religa na câmera, até 2 vezes. Live parada de propósito não volta. | **Deixar parada** |
| O sistema não responde há 1 min | Reinicia e continua o mesmo culto, 1 vez por culto. | **Esperar** |

| Situação | O que fazer |
|---|---|
| Sugestão errada | **Recusar**. Se insistir, ponha o módulo em **Desligado** ou use **PARAR AUTOMAÇÃO**. |
| Transcrição "lenta" | O computador está cheio: ela lê mais depressa e, se passar de 10 s de atraso, salta para o que está sendo dito agora. As artes novas esperam um pouco. Não precisa fazer nada. |
| Transcrição "manual" | Parou (placa de vídeo travada); siga pelo Holyrics. Tenta voltar sozinha a cada 10 segundos. |
| Holyrics fechou ou travou | O programa tenta reabrir sozinho. Se avisar que não deu, reabra na mão; o Copilot reconecta. |
| A letra não aparece no OBS | **Ajustes › Transmissão › Letra no OBS** com o OBS aberto (o programa liga o websocket; se pedir, feche e abra o OBS). |
| A luz caiu no meio do culto | Ligue o computador e entre no Windows. O programa abre, liga o sistema e, se a live estava no ar, põe ela de volta (até 1 h depois da queda). Se alguém tinha encerrado o culto, nada liga sozinho. |
| A arte do telão sumiu da live quando o culto abriu | É assim mesmo: arte posta antes do culto sai da live para não cobrir a câmera e continua no telão. Para pôr na live, mostre de novo. |
| Câmera "sem sinal" no painel | Ela fica fora da live até a imagem voltar, e chega um aviso no celular. Confira se está ligada e o cabo dela. |
| A live não começou sozinha | Veja o aviso no celular: sem sinal de câmera, OBS fechado ou o programa não estava aberto às 8h. Comece pelo OBS normalmente. |
| A câmera não entrou na saudação | Troque a cena no OBS à mão; o programa não desfaz. |
| A contagem está na hora errada | **Ajustes › Contagem e TV › Início do culto** e os **dias**; para hoje, use +2/+5/+10. |
| A versão nova não chegou neste computador | A versão pode estar em teste em outro computador antes de ser liberada. |
| TV da entrada com barras coloridas | Câmera sem sinal fica fora da TV (ficam as fotos). Se aparecer, confira a versão em Ajustes › Atualizações. |
| Painel não abre no tablet | Mesmo Wi-Fi e sistema ligado. |
| Som da mesa parou | Microfone no celular ligado (verde) e segure **para usar este celular como som** ([seção 15](#15-celular-e-tablet)). |
| O programa não abre | Menu Iniciar › Culto Copilot › **Reparar instalação**. |
| O notebook desligou | Religue, abra o programa e **Ligar o sistema**. |
| Qualquer dúvida no meio do culto | **PARAR AUTOMAÇÃO** e siga pelo Holyrics. O culto não depende do Copilot. |

Ainda com problema? **Relatar** ([seção 17](#17-relatar-um-problema-ou-pedir-uma-melhoria)).

---

## 19. Onde fica cada coisa

| Quero… | Onde |
|---|---|
| Ligar antes do culto | **Operação › Ligar o sistema** |
| Dar mais tempo na contagem | **Operação › Contagem › +2 / +5 / +10 min** |
| Mudar dias e horário dos cultos | **Ajustes › Contagem e TV** (ou o tour) |
| Live sozinha, cenas, título | **Ajustes › Contagem e TV** |
| Textos dos slides de pré-culto | **Ajustes › Contagem e TV** |
| Convites da TV da entrada | **Ajustes › Contagem e TV › TV da entrada** |
| Letra na transmissão | **Ajustes › Transmissão › Letra no OBS** |
| Várias câmeras | **Ajustes › Transmissão › Câmeras no OBS** |
| YouTube | **Ajustes › Transmissão › YouTube da live** |
| Instagram dos cortes | **Ajustes › Transmissão › Instagram dos cortes** |
| Fotos do culto | **Ajustes › Fotos** |
| Opções dos cortes e do Instagram | **Ajustes › Contagem e TV** |
| Ver, aprovar ou tirar um corte | **Ajustes › Cortes** |
| Versão da Bíblia no telão | **Ajustes › Holyrics** |
| Anotações da pregação | **Escriba** |
| Ver a versão ou atualizar | **Ajustes › Atualizações** |
| Painel e câmeras dentro do OBS | **Ajustes › Transmissão › Painéis dentro do OBS** |
| Transcrição online | **Ajustes › Transcrição** |
| Artes das frases | **Ajustes › Instalação › Artes das frases** |
| Refazer o tour | **Ajustes › Geral › Tour de boas-vindas** |
| Tirar uma dúvida com IA | **Ajuda** (barra lateral) |
| Reportar um erro | **Relatar** |
