# Manual: mandar os vídeos para a TV

Opcional. Sem isso, o botão **Abrir no YouTube** continua funcionando.

**Tempo:** uns 10 minutos, uma vez só. **Custo:** nada.

**Por que precisa disso?** O YouTube não deixa um site falar direto com a TV. Você cria um pequeno intermediário (um **proxy**) gratuito na Cloudflare.

**Antes de começar, tenha:** o app [instalado](MANUAL-INSTALACAO.md) e uma TV com o app do YouTube.

> Este proxy é **diferente** do Worker do [Modo Festa](LEIA-ME-SALA.md). São dois, com endereços diferentes. Não troque um pelo outro.

## Passo 1: criar a conta na Cloudflare

1. Crie uma conta grátis em <https://dash.cloudflare.com>.
2. Confirme o e-mail pela mensagem que a Cloudflare enviar.
3. Se, no primeiro acesso, ela pedir para escolher um **subdomínio** `workers.dev`, escolha um nome. Ele fará parte do endereço do proxy.

## Passo 2: publicar o proxy

1. No painel, abra **Workers & Pages** › **Create application**.
2. Escolha **Start with Hello World!** (pode aparecer como um modelo na galeria).
3. Dê um nome, por exemplo `karatube`, e clique em **Deploy**. Isso publica um exemplo, que você vai trocar.
4. Clique em **Edit code**.
5. Abra o [código do proxy (`worker.js`)](https://raw.githubusercontent.com/thyagoa/karatube/main/worker.js), selecione tudo e copie.
6. No editor da Cloudflare, apague tudo, cole e clique em **Deploy**.
7. Copie o endereço, que termina em `.workers.dev` (ex.: `https://karatube.seunome.workers.dev`).

✅ **Deu certo se**, ao abrir o endereço no navegador, aparecer `not found`. Parece erro, mas é o esperado: o proxy só responde aos pedidos do app.

## Passo 3: configurar no app

1. No KaraTube: **Ajustes › Enviar para a TV**.
2. Em *Endereço do proxy*, cole o endereço completo, com `https://`.

Depois de preenchido, o campo fica protegido. Para mudar: **Trocar endereço**.

## Passo 4: parear com a TV

1. Na TV, abra o YouTube › **Configurações** › **Vincular com código da TV**.
2. No app, digite os 12 dígitos e toque em **Parear**.

✅ **Deu certo se** o cartão mostrar **Pareada** com o nome da TV.

## Passo 5: testar

1. Coloque uma música na fila.
2. Toque no botão de **TV**.

✅ **Deu certo se** o vídeo começar na TV.

**Outros aparelhos seus:** repita os passos 3 e 4 em cada um, com o mesmo proxy. No Modo Festa, os moderadores não precisam: o envio passa pelo aparelho do dono.

---

## Usando

- O botão de TV existe na fila, na barra da música e em cada versão. Na lista de versões, ele também faz aquela versão virar a música da vez, com **Desfazer**.
- Cada envio começa uma lista nova na TV, só com aquele vídeo. Algumas TVs recolocam o vídeo anterior logo atrás; o app percebe e o retira alguns segundos depois.

## Avanço automático

O app passa para a próxima música sozinho.

1. No topo da **Fila**, marque **Avanço automático** (aparece com a TV pareada).
2. Envie a música da vez para a TV.

Quando o vídeo acaba, o app marca **Cantei** e manda a próxima. No fim da fila, avisa e para.

- O app precisa ficar **aberto, em primeiro plano e com a tela ligada**. Ele pede ao Android para a tela não apagar sozinha, mas o botão de bloqueio e a troca para outro app interrompem ([tabela por situação](MANUAL-DE-USO.md#quando-o-app-precisa-ficar-aberto-e-com-a-tela-ligada)).
- Enquanto está agindo, **Cantei** e **Não cantei** somem e fica só **Pular para a próxima** (no cartão da fila e na mini-barra). Dê as estrelas durante a música. Para voltar ao modo manual, desmarque a caixa.
- **Pular** pede confirmação, tira a música da fila **sem contar como cantada** e manda a próxima para a TV. No Modo Festa, só o dono pula.

- Com o Avanço automático agindo, mandar para a TV uma música que **não é a da vez** abre uma pergunta: **Mandar para a TV agora** (ela vira a da vez e a que tocava passa a ser a próxima, sem contar como cantada), **Colocar na fila** ou **Cancelar**. Isso evita pôr uma música em cima da outra por acidente.
- Com a caixa ligada e a fila vazia, a primeira música que você colocar na fila já vai para a TV sozinha (só no aparelho que controla a TV, fora de uma festa).
- Ele só avança se viu o vídeo tocar até perto do fim. Para de acompanhar se a TV for fechada no meio, se outro vídeo entrar por fora do app ou se nada tocar em 2 minutos.
- A pausa na TV não é acompanhada com precisão.
- Testado numa TV Samsung de 2023. Outros modelos podem se comportar de outro jeito.

## Atualizar o proxy

O diagnóstico e o avanço automático precisam do `worker.js` publicado a partir da versão 1.27.0 do app. Se o seu é anterior: **Workers & Pages** › o seu proxy › **Edit code** › apague, cole o [`worker.js` atual](https://raw.githubusercontent.com/thyagoa/karatube/main/worker.js) e **Deploy**.

**Sync fork não atualiza este proxy:** ele foi colado à mão.

## Diagnóstico da TV

Com a TV pareada, em **Ajustes › Enviar para a TV › Mostrar diagnóstico**:

- **Só escutar:** mostra por 20 segundos o que a TV informa.
- **Escutar e enviar o 1º da fila:** o mesmo, enviando um vídeo no meio.
- **Escutar até o fim do vídeo (máx. 10 min):** acompanha o vídeo tocando. A TV testada avisa o fim de um jeito diferente, então essa opção pode não anunciar o fim; isso não afeta o avanço automático.
- **Copiar resultado:** copia o texto para mandar a quem for ajudar.

## Não funcionou?

Veja [problemas com a TV](PROBLEMAS.md#tv). O recurso não é oficial: se o YouTube mudar algo, pode parar um dia.

> Os nomes dos menus podem mudar. Foram conferidos na documentação em dezembro de 2026; o [guia oficial da Cloudflare](https://developers.cloudflare.com/workers/get-started/dashboard/) é a referência.
