# Problemas frequentes

Procure pela **mensagem** ou pelo **sintoma**.

- [Instalação e atualização](#instalação-e-atualização)
- [Fork](#fork)
- [Sincronização e token](#sincronização-e-token)
- [Cadastro](#cadastro)
- [Aparelhos e Ajustes](#aparelhos-e-ajustes)
- [Instalação do Worker da festa](#instalação-do-worker-da-festa)
- [Modo Festa](#modo-festa)
- [TV](#tv)
- [Fila, YouTube e listador](#fila-youtube-e-listador)
- [Como pedir ajuda](#como-pedir-ajuda)

---

## Instalação e atualização

### O Chrome diz "app já instalado", mas não vejo o ícone
Procure o KaraTube na gaveta de apps. Se não estiver, use **⋮ › Adicionar à tela inicial › Criar atalho**.

### O app não atualiza
1. **Ajustes › Versão do app › Verificar atualização › Atualizar agora**.
2. Se diz que já está na mais nova e você tem fork, o fork está atrasado: veja [abaixo](#meu-app-está-numa-versão-antiga-fork).

### Os dados sumiram
Limpar os dados do site no navegador apaga a cópia do aparelho. Ligue a sincronização de novo com o mesmo repositório: o catálogo volta. A fila, os ajustes e o token não voltam. Sem sincronização, só um backup recupera.

---

## Fork

### Meu app está numa versão antiga (fork)
Um fork **não se atualiza sozinho**.
1. No GitHub, abra o **seu** fork.
2. **Sync fork** › **Update branch**.
3. Espere uns minutos.
4. No app: **Ajustes › Versão do app › Verificar atualização › Atualizar agora**.

Isso também atualiza o Worker da festa de quem instalou [pelo caminho A](LEIA-ME-SALA.md#caminho-a-pelo-site-ligado-ao-github-recomendado). Não atualiza o proxy da TV.

### "Sync fork" fala em conflito ou pede um pull request
Algum arquivo do seu fork foi alterado. Se você **não** quer guardar essa alteração, a saída mais simples é apagar o fork (**Settings** do repositório › **Delete this repository**) e fazer outro. Depois, ligue o **Pages** de novo e reconecte o Worker da festa, se usava. O seu repositório de dados é outro e **não** deve ser apagado.

⚠️ Antes de apagar, confira duas vezes o nome: apague `karatube`, **nunca** `karatube-dados`.

### O endereço do meu fork dá erro 404
1. No fork: **Settings › Pages**. A *Source* deve ser **Deploy from a branch**, branch **main**, pasta **/ (root)**.
2. Espere alguns minutos depois de salvar.
3. Confira o endereço: `https://SEU-USUARIO.github.io/karatube/`.
4. Se continuar, confira se o seu e-mail do GitHub está confirmado e salve de novo a configuração do **Pages**.

---

## Sincronização e token

### "Escreva o repositório assim: usuario/repositorio"
Digite só `SEU-USUARIO/karatube-dados`, sem `https://github.com/`, sem espaços e sem barra no fim.

### "Repositório não encontrado, ou o token não tem acesso a ele."
- O nome tem erro de digitação, ou o usuário está errado (não é `thyagoa`: é o seu).
- Ao criar o token, o repositório de dados não foi selecionado em **Only select repositories**. Edite o token ou gere outro.

### "Token inválido ou expirado. Gere outro no GitHub."
Gere um [token novo](MANUAL-INSTALACAO.md#passo-3-gerar-o-token), cole em *Token de acesso* e toque em **Salvar e sincronizar**.

### "O GitHub recusou: o token não tem permissão para gravar neste repositório."
No token, a permissão **Contents** precisa estar em **Read and write** (não só *Read*).

### "O GitHub pediu para esperar."
O GitHub limita quantos pedidos aceita em pouco tempo. Espere o tempo indicado e toque em **Sincronizar agora**. É mais comum na primeira vez de um catálogo grande.

### "Sem conexão com o GitHub." / "Sem internet."
Confira a internet. Redes de trabalho e alguns bloqueadores impedem o acesso ao `api.github.com`.

### A primeira sincronização demora muito
Normal com muitas capas. Deixe o app aberto e a tela ligada e veja a contagem no cartão. Se parar, o cartão mostra o erro e o passo: toque em **Tentar de novo**. Se repetir, **Copiar detalhes** e envie a quem for ajudar.

### Abriu a janela "Dois catálogos"
O aparelho já tinha músicas e o repositório também. **Juntar os dois** não perde nenhuma música; **Usar o do repositório** tira as do aparelho; **Cancelar** não sincroniza nada, e o cadastro fica bloqueado até escolher. Para ver a janela de novo, toque em **Sincronizar agora** ([detalhes](MANUAL-AJUSTES.md#trocar-de-repositório)).

### "Código repetido com outro aparelho. Mudou aqui: …"
Dois aparelhos criaram músicas ou versões com o mesmo código antes de sincronizar. As duas foram mantidas; a deste aparelho ganhou o código mostrado. Se você anotou o código antigo em algum lugar, atualize.

### "O repositório de dados é público."
No GitHub, abra o repositório de dados › **Settings** › no fim da página, **Change visibility** › **Make private**. Depois toque em **Sincronizar agora**. Se quiser mesmo deixar público, o app pede confirmação nesse toque.

### Um aparelho não mostra as músicas do outro
Confira se os dois usam **exatamente o mesmo** repositório e toque em **Sync** nos dois (primeiro no que tem as músicas).

---

## Cadastro

### "Ligue a sincronização antes de cadastrar"
A sincronização nunca terminou com sucesso neste aparelho. Siga o [passo 4](MANUAL-INSTALACAO.md#passo-4-instalar-no-celular-e-ligar-a-sincronização) e confira **Tudo em dia**.

### O título e o canal não se preenchem
- **"O YouTube não deixa ler os dados deste vídeo"** ou parecido: o dono do vídeo desativou a incorporação. Preencha à mão; o vídeo toca normalmente.
- Mensagem com **"(sem internet?)"**: confira a conexão.

### O romaji não funciona
A primeira vez baixa um dicionário (~17 MB) e precisa de internet.

---

## Aparelhos e Ajustes

### O mesmo aparelho aparece duas vezes na lista
Acontece quando o app é reinstalado, quando os dados são limpos ou quando se usa dois endereços (o original e o fork): cada vez conta como um aparelho novo. Em **Ajustes › Este aparelho**, toque em **Remover** no registro antigo. [Como funciona](MANUAL-AJUSTES.md#este-aparelho).

### "A faixa deste aparelho já era de outro."
Não é erro. O app escolheu uma faixa livre para os códigos não se repetirem.

### Removi um aparelho e ele voltou
Ele sincronizou de novo. Desconecte a sincronização nele, ou apague o token dele no GitHub, e remova outra vez.

### Perdi um aparelho
1. No GitHub: **Settings › Developer settings › Personal access tokens › Fine-grained tokens** e apague o token dele.
2. No app, em **Ajustes › Este aparelho**, remova o aparelho.

### A lixeira de um idioma está apagada
Há músicas usando esse idioma, ou ele é um dos que já vêm no app. Troque o idioma dessas músicas e tente de novo.

### Não vejo o cartão "Organizar códigos"
Ele só aparece com a sincronização funcionando neste aparelho.

### Não acho o campo do endereço do Worker da festa
Ele só aparece fora de uma sala. Toque em **Sair da sala**.

---

## Instalação do Worker da festa

### A publicação (build) falhou
Na Cloudflare, abra o Worker › **Deployments** › histórico de publicações, e leia o erro. Confira:
- o **nome** do Worker é `karatube-sala`;
- o **Deploy command** é `npx wrangler deploy -c wrangler-sala.toml`;
- o repositório conectado é o fork `karatube`, e não o `karatube-dados`.

Para mudar o comando depois: Worker › **Settings** › **Builds**.

### A publicação deu certo, mas o endereço não mostra `karatube-sala ok`
- Quase sempre falta o `-c wrangler-sala.toml` no *Deploy command*. Corrija e publique de novo.
- Confira se copiou o endereço do Worker da festa, e não o do proxy da TV (esse mostra `not found`).
- Em conta nova, o endereço pode levar alguns minutos para responder.

### A Cloudflare pede subdomínio ou confirmação de e-mail
Confirme o e-mail da conta e escolha um subdomínio `workers.dev`. Depois publique de novo.

### Colei o código num "Hello World" e não funciona
Esse jeito não serve para o Worker da festa. Apague o Worker e siga o [caminho A](LEIA-ME-SALA.md#caminho-a-pelo-site-ligado-ao-github-recomendado).

---

## Modo Festa

### O cartão fica em "sem conexão" ou "conectando…"
1. Abra o endereço do Worker no navegador: precisa mostrar `karatube-sala ok`.
2. No app, o endereço deve começar com `https://` e ser o do Worker **da festa**.
3. Para corrigir: **Sair da sala** › **Trocar endereço** › criar a sala de novo.

### "Worker da sala desatualizado"
Veja [como atualizar](LEIA-ME-SALA.md#9-atualizar-o-worker). Mostrar `karatube-sala ok` só quer dizer que o Worker está no ar, não que está atualizado.

### A festa conecta, mas o catálogo não aparece para o convidado
Confira, nesta ordem:
1. **Convidados podem navegar** (ou **pesquisar**) está ligado no dono.
2. O dono está com o app aberto e **Dono · conectado**.
3. O cartão mostra **catálogo na sala: N versões**, com N maior que zero. Se está zero, o dono precisa ter músicas no aparelho.
4. Não há aviso de **Worker desatualizado**. Se há, atualize (fork atrasado é a causa mais comum).
5. O convidado toca em **Atualizar** ou **Tentar de novo**, ou sai e entra pelo link.

### "A sala não respondeu"
Toque em **Tentar de novo**. Se persistir, veja os dois itens acima.

### "Sala não encontrada" ou "A festa acabou"
Código errado, festa encerrada, ou parada há 3 dias. Peça o link de novo.

### "Este link de sala não tem o endereço do Worker."
O link veio incompleto. Peça para o dono usar **Copiar link** ou **QR code**.

### O moderador entrou como convidado
- Cole o endereço do Worker em **Ajustes › Modo Festa** **antes** de entrar. Pelo link, sem o endereço colado, o aparelho entra como convidado (proteção contra link falso).
- O moderador precisa estar ligado ao **mesmo repositório de dados** que o dono.
- O dono precisa ter a sincronização ligada **ao criar** a sala. Se apareceu "Não consegui criar a chave dos moderadores", arrume a sincronização e toque em **Trocar código**.

### Depois de entrar na festa de um amigo, a minha não funciona
Até a versão 1.32.1, entrar por link gravava o Worker **do amigo** por cima do seu. A partir da 1.32.2 isso não acontece mais, mas um endereço já trocado não volta sozinho: saia da sala, toque em **Trocar endereço** em *Modo Festa* e cole o seu.

### Perdi o comando da festa
Se você só saiu da sala, entre de novo **no mesmo aparelho**, pelo código ou pelo link: o comando volta. Se os dados do aparelho foram limpos, crie uma sala nova; a antiga some sozinha.

### "KaraTube já está aberto em outra janela"
O app só deixa uma janela por vez, para uma não apagar o que a outra mudou (acontece com o app instalado e uma aba do Chrome abertos juntos, ou duas janelas no DeX). Toque em **Usar esta janela**: a outra grava o que tinha e fica pausada. Ou feche esta.

### "Não consegui gravar neste aparelho"
O armazenamento falhou, em geral por falta de espaço. Libere espaço e deixe o app aberto: ele tenta de novo sozinho. Se continuar, sincronize ou salve um backup antes de fechar.

### Cantei e Não cantei sumiram
O Avanço automático está agindo (neste aparelho ou no do dono): ele marca como cantada quando o vídeo acaba, e o botão **Pular para a próxima** tira a música sem contar. O dono desliga a caixa no topo da Fila para voltar ao modo manual.

### No moderador, os botões não travam no Avanço automático
Atualize o Worker da sala e o app em todos os aparelhos.

### O pedido de cadastro não envia
O Worker está desatualizado, ou o convidado já tem 5 pedidos aguardando.

---

## TV

### "Falta o endereço do proxy nos Ajustes."
Faça o [passo 3 do manual da TV](LEIA-ME-TV.md#passo-3-configurar-no-app).

### "Código não reconhecido. Confira o código na TV."
Gere um código novo na TV (**Vincular com código da TV**) e digite os 12 dígitos.

### "Não consegui falar com a TV (…)"
- Abra o endereço do proxy no navegador: deve mostrar `not found`. Se mostrar `karatube-sala ok`, você colou o Worker da **festa** no lugar do proxy da TV.
- Se mostrar `Hello World`, o código do `worker.js` não foi colado e publicado.

### "A TV não respondeu."
Ligue a TV com o YouTube aberto. Se continuar, **Desparear** e parear com um código novo.

### A TV volta para o vídeo anterior
Atualize o app. Se continuar, use o **Diagnóstico da TV** e copie o resultado.

### O Avanço automático não passou para a próxima
- A caixa está marcada no topo da Fila?
- A música foi enviada pelo app?
- O app ficou em primeiro plano, com a tela ligada? Bloquear o aparelho ou trocar para outro app interrompe ([quando isso é preciso](MANUAL-DE-USO.md#quando-o-app-precisa-ficar-aberto-e-com-a-tela-ligada)).
- O proxy é antigo? [Atualize o `worker.js`](LEIA-ME-TV.md#atualizar-o-proxy).
- Em festa: se a sala caiu por mais de 2 minutos, marque **Cantei** e envie a próxima.

### Moderador não consegue mandar para a TV
O aparelho do dono precisa estar com o KaraTube em primeiro plano e a tela ligada, conectado à festa e pareado com a TV.

---

## Fila, YouTube e listador

### "Abrir no YouTube" não abre o app
Funciona no Android com o app do YouTube instalado. No computador, abre numa aba.

### Importei o arquivo de um amigo e uma música não entrou
Veja o relatório da importação: ele diz o motivo de cada uma.

### No listador, uma música está na letra errada
O filtro usa o começo do título (às vezes o cantor), e a leitura de kanji pode errar. Procure pelo campo de texto.

---

## Como pedir ajuda

Mande, junto com o pedido:

1. **Print** da tela com a mensagem exata (**sem mostrar o token**);
2. a **versão do app** (**Ajustes › Versão do app**);
3. se usa o app original ou um **fork**;
4. na sincronização, o texto de **Copiar detalhes**;
5. na festa, o que aparece ao abrir o endereço do Worker no navegador.

Nunca mande o **token**. Se ele vazar, apague-o no GitHub e gere outro.

### "O link está quebrado" ao mandar para a TV ou abrir no YouTube
A versão está marcada como **link quebrado**, então o app não tenta tocar. Se ela tiver outra versão, o aviso leva às versões; se não tiver, leva a cadastrar uma **nova versão** com outro vídeo. Se o vídeo voltou a funcionar, marque o link como funcionando no menu da versão.
