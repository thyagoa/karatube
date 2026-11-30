# Enviar para a TV — como ligar (uma vez só)

O YouTube não deixa um site falar direto com a TV pelo navegador. Por isso você cria um "proxy" grátis. É opcional: sem ele, **Abrir no YouTube** continua funcionando.

1. Crie uma conta grátis em <https://dash.cloudflare.com> (não precisa de cartão).
2. **Workers & Pages › Create › Create Worker**, dê um nome (ex.: `karatube`) › **Deploy**.
3. **Edit code**, apague tudo e cole o conteúdo de [`worker.js`](worker.js) › **Deploy**.
4. Copie o endereço (ex.: `https://karatube.seunome.workers.dev`).
5. No KaraTube: **Ajustes › Enviar para a TV** › cole o endereço em *Endereço do proxy*.
6. Na TV: YouTube › Configurações › **Vincular com código da TV**. Digite os 12 dígitos no KaraTube e toque em **Parear**.
7. Pronto: o botão de TV da fila, da barra da música e das versões envia o vídeo.

Em cada aparelho que for falar com a TV, repita os passos 5 e 6, com o mesmo proxy. No Modo Festa, os moderadores não precisam: o pedido passa pelo aparelho do dono.

## Como o envio funciona
Cada envio começa uma lista nova na TV, só com aquele vídeo. Algumas TVs recolocam o vídeo que estava tocando logo atrás do novo; o app percebe e o retira alguns segundos depois, quando o novo já está tocando.

## Avanço automático
No topo da **Fila**, marque **Avanço automático** e envie a música da vez. Quando o vídeo acaba, o app marca **Cantei** e manda a próxima.

- O app precisa ficar aberto, com a tela ligada.
- Enquanto está agindo, **Cantei** e **Não cantei** ficam travados. Dê as estrelas durante a música; para voltar ao modo manual, desmarque a caixa.
- Ele deixa de acompanhar se a TV for fechada no meio, se outro vídeo entrar por fora do app ou se nada tocar em 2 minutos.
- A pausa na TV não é acompanhada com precisão.
- Na festa, veja o [LEIA-ME-SALA.md](LEIA-ME-SALA.md).

## Atualizar o proxy
O diagnóstico e o avanço automático precisam do `worker.js` publicado a partir da versão 1.27.0 do app, que também aceita GET e repassa os eventos da TV ao vivo. Se o seu proxy é anterior: **Workers & Pages** › seu proxy › **Edit code** › apague, cole o `worker.js` atual e **Deploy**. O envio de vídeos continua funcionando com o proxy antigo.

## Diagnóstico da TV
Em **Ajustes › Enviar para a TV**:
- **Só escutar:** mostra por 20 segundos o que a TV informa.
- **Escutar e enviar o 1º da fila:** faz o mesmo e envia um vídeo no meio.
- **Escutar até o fim do vídeo (máx. 10 min):** acompanha o vídeo que está tocando. A TV testada avisa o fim de um jeito diferente do que essa opção procura, então ela pode não anunciar o fim; isso não afeta o avanço automático.
- **Copiar resultado:** copia o texto para você mandar a quem for ajudar.

## Se parar de funcionar
O recurso não é oficial: se o YouTube mudar algo, pode parar um dia. Confira se a TV está ligada com o YouTube aberto; se preciso, toque em **Desparear** e pareie de novo com um código novo.
