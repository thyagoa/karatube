# Manual do Modo Festa (fila compartilhada)

Uma fila só para todos os aparelhos, com os amigos pedindo músicas pelo celular deles.

| Papel | Quem é | Como entra |
|---|---|---|
| **Dono** | Quem cria a festa | Cria a sala no app |
| **Moderador** | Aparelhos que acessam o **seu** repositório de dados | Digita o código da sala |
| **Convidado** | Os amigos | Link ou QR code, sem instalar nada e sem conta |

**Só o dono precisa instalar alguma coisa**, uma vez só. Se você é convidado, pare aqui: é só abrir o link.

**Tempo:** uns 15 minutos. **Custo:** nada.

**Antes de começar, tenha:**

- [ ] o app [instalado](MANUAL-INSTALACAO.md), com a sincronização ligada;
- [ ] a conta no GitHub;
- [ ] uma conta grátis na [Cloudflare](https://dash.cloudflare.com), com o e-mail confirmado (a mesma da TV serve).

> O Worker da festa é **separado** do proxy da TV. São dois endereços diferentes.

## 1. Instalar o Worker (uma vez só)

O Worker é o "ponto de encontro" da festa. Há dois caminhos; **use o A**, que não instala nada no computador.

⚠️ **Não crie um "Hello World" para colar o código**: o Worker da festa precisa do arquivo de configuração `wrangler-sala.toml`, e só os caminhos abaixo o usam.

### Caminho A: pelo site, ligado ao GitHub (recomendado)

**A1. Faça o fork** (pule se já tem): em <https://github.com/thyagoa/karatube>, **Fork** › **Create fork**.

**A2. Crie o Worker a partir do fork:**

1. Na Cloudflare, **Workers & Pages** › **Create application**.
2. Escolha **GitHub**. Autorize o acesso quando pedir.
3. Selecione o **seu** repositório `karatube` (não o `karatube-dados`).

**A3. Configure o projeto. Confira os três campos antes de publicar:**

| Campo | O que colocar |
|---|---|
| Nome do projeto | `karatube-sala` (exatamente assim) |
| **Build command** | vazio |
| **Deploy command** | `npx wrangler deploy -c wrangler-sala.toml` |

O campo *Deploy command* vem preenchido com `npx wrangler deploy`. **Acrescente o ` -c wrangler-sala.toml` no final.** É o erro mais comum.

**A4.** Clique em **Save and Deploy** (ou **Deploy**) e espere terminar.

Com esse caminho, tudo o que chega à branch **main** do seu fork é publicado sozinho.

### Caminho B: pelo computador, com o Wrangler

Para quem já usa [Node.js](https://nodejs.org). Numa pasta com `worker-sala.js` e `wrangler-sala.toml`:

```
npx wrangler login
```

```
npx wrangler deploy -c wrangler-sala.toml
```

### Conferir

O endereço é algo como `https://karatube-sala.seunome.workers.dev`. Ele aparece na página do Worker (no caminho B, o comando mostra).

✅ **Deu certo se**, ao abrir o endereço no navegador, aparecer `karatube-sala ok`.

❌ Apareceu outra coisa? Veja [problemas para instalar o Worker](PROBLEMAS.md#instalação-do-worker-da-festa).

## 2. Criar a festa

No aparelho que vai ser o **dono** (de preferência o que está pareado com a TV):

1. **Ajustes › Modo Festa**.
2. Cole o endereço do Worker, com `https://`.
3. **Opcional:** preencha **Nome na sala** (é o que os convidados veem em "Festa de…").
4. Toque em **Criar sala (sou o dono)**.

✅ **Deu certo se** aparecer o código da sala e o cartão disser **Dono · conectado**.

5. Confira se o cartão mostra **catálogo na sala: N versões** com um número maior que zero (pode levar alguns segundos). É o catálogo indo para a sala.

O endereço do Worker fica protegido depois de preenchido. Para mudar, saia da sala e use **Trocar endereço**.

⚠️ **Durante a festa, no aparelho do dono: KaraTube em primeiro plano e tela ligada.** Sem isso, os moderadores não conseguem mandar para a TV e o Avanço automático não passa de música. O app pede ao Android para a tela não apagar sozinha, mas o botão de bloqueio e a troca para outro app (como o YouTube) interrompem. Os convidados não precisam disso. Veja a [tabela por situação](MANUAL-DE-USO.md#quando-o-app-precisa-ficar-aberto-e-com-a-tela-ligada).

## 3. Convidar

Use **Copiar link**, **Compartilhar** ou **QR code**. O convidado abre, digita o nome e entra. O nome não pode ficar vazio, nem ser um link (o app avisa "Aqui vai o seu nome, não o link da música"), nem ter só símbolos: ele aparece como "pedido por" para todo mundo.

Mande o **link** (ou o QR code): ele já leva o endereço do Worker. Só o código não basta para quem nunca configurou nada.

O endereço que vem no link vale **só para aquela festa**. Se o convidado já tem um Worker configurado, ele **não é trocado**.

## 4. Opções do dono

- **Convidados podem pesquisar:** mostra a busca (título, cantor ou código).
- **Convidados podem navegar:** mostra a lista do catálogo, com filtros. Começa **desligado**.
- Com as duas desligadas, o convidado só pede digitando o código (ex.: `000123-01`).
- **Pedidos por pessoa:** 1 a 5, ou sem limite.
- **Trocar código:** todos saem e entram de novo com o código novo (a fila continua).
- **Encerrar sala:** todos saem e o código deixa de valer.
- **Tema:** o convidado usa o tema que você escolheu em Aparência; em "Sistema", cada um segue o seu.

## 5. Moderadores

São aparelhos que acessam o mesmo repositório de dados que o dono (cada um pode ter o seu token).

1. No aparelho, ligue a sincronização com o **mesmo** repositório de dados.
2. **Ajustes › Modo Festa** › cole o endereço do Worker.
3. Em *Entrar numa sala*, digite o código › **Entrar**.

Também dá para entrar pelo link, **desde que o endereço já esteja colado**. Sem ele, o aparelho entra como **convidado**: é a proteção contra link falso, porque moderador recebe e envia o catálogo.

Se isso acontecer: saia da festa, cole o endereço e entre pelo código.

✅ **Deu certo se** o cartão disser **Moderador**.

Moderadores fazem tudo na fila, marcam **Cantei** e abrem no YouTube. Para mandar à TV, o aparelho do **dono** precisa estar aberto e conectado. Ao sair, o moderador volta à fila que tinha; o dono fica com uma cópia da fila daquele momento.

- Um pedido que chega enquanto alguém mexe na fila (inclusive no **Desfazer**) continua nela.
- Se a fila tiver uma música que o aparelho do moderador ainda não tem, ela aparece com o nome e o aviso para sincronizar.
- A lista que os convidados veem segue o catálogo do **dono**. O moderador só acrescenta músicas novas e correções dele.

## 6. O que o convidado vê

- **Topo:** "Festa de *nome*", quantas pessoas há e três botões: **pedir cadastro de um vídeo**, **sincronização** e **mini QR**.
- **Lista:** toque numa música para ver origem, tags, **Ver letra** (quando houver) e as versões, com **Pedir**.
- **Filtros:** idioma, década, origem, voz, tipo de vídeo, tags e ordem.
- **Barra de baixo:** o que está tocando e a fila; ele pode tirar os próprios pedidos.
- **Catálogo novo:** o ícone de sincronização fica rosa; **Atualizar** baixa de novo.
- **Sem conexão:** barra laranja; o que já foi baixado continua na tela.

## 7. Pedidos de cadastro de vídeo

- O convidado cola o link de um vídeo que não está no catálogo (com recado opcional) e acompanha em **Meus pedidos**.
  - Quando o pedido é cadastrado, o convidado recebe um aviso na tela: **"Cadastrada: …"** com o botão **Adicionar à fila**. Se o catálogo da festa ainda não tem a música, o primeiro aviso só informa, e o aviso com o botão vem assim que o catálogo atualiza. Quem estava desconectado quando foi cadastrado não recebe o aviso: vê o status em **Meus pedidos**.
- Dono e moderadores veem o cartão **Pedidos de cadastro** no topo de **Cadastrar**.
- O botão **Cadastrar** (barra de baixo no celular, trilho no tablet) mostra um círculo com quantos pedidos ainda aguardam. Ele some quando não há nenhum e mostra **99+** acima de 99.
  - **Cadastrar** preenche o campo da URL. Depois de salvo, o pedido aparece como cadastrado; **Dispensar** apaga para todos.
  - **Recusar** abre o motivo (opcional, até 120 caracteres); quem pediu vê a recusa.
- Pedidos iguais de pessoas diferentes viram um só. Limite: 5 aguardando por pessoa, 200 no total. Somem com a festa.

## 8. Avanço automático na festa

- Só o **dono** liga ([como funciona](LEIA-ME-TV.md#avanço-automático)).
- Enquanto age, **Cantei** e **Não cantei** somem no dono e nos moderadores. O dono tem o botão **Pular para a próxima**; o moderador não. Tirar da fila e mudar a ordem das próximas (arrastando pelo ícone ⋮⋮) continuam liberados.
- Quem marca Cantei é o aparelho do dono; o histórico e a nota ficam nele.
- Se a fila mudar no meio da música, no fim do vídeo o app não marca nada e manda a música que está na vez.
- Se o dono estiver sem conexão com a sala no fim do vídeo, o app espera até 2 minutos.

## 9. Atualizar o Worker

Quando o app avisar **"Worker da sala desatualizado"**:

**Instalou pelo caminho A:**

1. No seu fork, **Sync fork** › **Update branch**.
2. Na Cloudflare, no Worker, confira em **Deployments** se apareceu uma publicação nova.
3. Saia da sala e entre de novo.

Não cole código pelo painel neste caso: a próxima publicação vinda do GitHub substitui o que foi colado.

**Instalou pelo caminho B:** pegue os arquivos atuais e rode de novo `npx wrangler deploy -c wrangler-sala.toml`. Sem o computador, dá para colar pelo site: copie o [`worker-sala.js` atual](https://raw.githubusercontent.com/thyagoa/karatube/main/worker-sala.js), depois **Workers & Pages** › **karatube-sala** › **Edit code**, substitua tudo e **Deploy**.

Durante a publicação as conexões caem por alguns segundos; os aparelhos reconectam e a fila é mantida. Mesmo assim, evite atualizar no meio da festa.

| Versão do app | O que depende do Worker novo |
|---|---|
| 1.35 | Pedidos que não somem ao mexer na fila, lista protegida de moderador desatualizado e identidade dos convidados |
| 1.30 | O Worker informa a versão; com um anterior, o app mostra "Worker desatualizado" |
| 1.29 | Travar Cantei / Não cantei dos moderadores no Avanço automático |
| 1.26 | Recusar pedido de cadastro |
| 1.24 | Pedidos de cadastro; canal, status do link e trecho da letra para o convidado |
| 1.21 | Navegar no catálogo, filtros, limite de pedidos, nome do dono, tema e aviso de catálogo novo |

## 10. Antes da festa (lista de conferência)

- [ ] App atualizado no aparelho do dono (**Ajustes › Versão do app**)
- [ ] Se tem fork: **Sync fork** feito
- [ ] Sala criada, cartão **Dono · conectado**, sem aviso de Worker desatualizado
- [ ] **Convidados podem navegar** ligado, se quiser que vejam a lista
- [ ] TV pareada e um vídeo de teste enviado
- [ ] Um segundo aparelho entrou pelo link e viu o catálogo
- [ ] Aparelho do dono na tomada, com o KaraTube em primeiro plano e a tela ligada

## 11. Segurança e limites

- O código da sala é o segredo: quem o tem entra, no mínimo, como convidado.
- O comando de dono fica só no aparelho dele. Se limpar os dados, perde o comando; a sala some depois de 3 dias sem uso.
- O moderador é reconhecido por um segredo no seu repositório privado de dados (`sala.json`). O token do GitHub não sai do aparelho.
- O Worker guarda um resumo do catálogo (código, título, cantor, idioma, ano, origem, dados da versão, canal, status do link, tags, vezes cantada, identificador do vídeo e trecho da letra). **Não vão** estrelas, favoritas, listas, histórico nem anotações. Capa só vai se for um link.
- O convidado recebe a lista em partes (150 por vez; 40 na busca).
- Códigos errados seguidos fazem esperar 30 segundos; as buscas têm limite por minuto.
- Um convidado não consegue tirar o pedido de outro. O limite de pedidos vale por aparelho: quem abrir uma aba anônima conta como outra pessoa (há um teto de 60 aparelhos novos por hora na mesma rede).
- Quem sabe o endereço do seu Worker consegue criar salas nele. Não publique o endereço.
- O app mantém a tela ligada durante a festa, porque o Android derruba a conexão com a tela apagada.

## Não funcionou?

Veja [problemas do Modo Festa](PROBLEMAS.md#modo-festa).

> Os nomes dos menus podem mudar. Foram conferidos na documentação em dezembro de 2026; a [documentação da Cloudflare](https://developers.cloudflare.com/workers/ci-cd/builds/) é a referência.
