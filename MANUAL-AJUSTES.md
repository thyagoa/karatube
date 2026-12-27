# Manual dos Ajustes

Tudo o que existe na aba **Ajustes**, na mesma ordem da tela. No tablet, os cartões aparecem em duas colunas.

| Cartão | Use quando quiser… | Precisa mexer na instalação? |
|---|---|---|
| [Aparência](#aparência) | mudar para claro ou escuro | Não |
| [Modo Festa](#modo-festa--fila-compartilhada) | fazer uma festa ou entrar numa | Só se for fazer festas |
| [Backup (só para você)](#backup-só-para-você) | guardar uma cópia ou importar um arquivo | Não |
| [Exportar para outra pessoa](#exportar-para-outra-pessoa) | dar músicas a um amigo | Não |
| [Idiomas](#idiomas) | criar um idioma novo | Não |
| [Fontes de dados online](#fontes-de-dados-online) | escolher de onde vêm capa, ano e letra | Não |
| [Sincronizar com o GitHub](#sincronizar-com-o-github) | ligar os seus dados | **Sim, é obrigatório** |
| [Este aparelho](#este-aparelho) | mudar o nome ou a faixa de códigos | Não (vem pronto) |
| [Enviar para a TV](#enviar-para-a-tv) | mandar vídeos para a TV | Só se for usar a TV |
| [Botão de adicionar à fila](#botão-de-adicionar-à-fila) | trocar o desenho do botão | Não |
| [Organizar códigos](#organizar-códigos) | tirar os buracos da numeração | Raramente |
| [Armazenamento](#armazenamento) | proteger os dados do aparelho | Recomendado uma vez |
| [Versão do app](#versão-do-app) | atualizar | De vez em quando |

**O que vale para todos os aparelhos e o que é só deste:** os **idiomas** e os **aparelhos cadastrados** são sincronizados. Todo o resto (aparência, endereços, TV, fontes, ícone da fila, token) é de cada aparelho: configure em cada um.

> **Aviso de backup:** quando passam 30 dias sem backup, aparece uma faixa no topo dos Ajustes. **Compartilhar agora** faz o backup; **Mais tarde** esconde por 7 dias.

---

## Aparência

Escolha **Claro**, **Escuro** ou **Sistema** (segue o tema do aparelho).

Se você for o dono de uma festa, os convidados veem o mesmo tema. Em **Sistema**, cada convidado segue o próprio aparelho.

## Modo Festa · fila compartilhada

A instalação está no [Manual do Modo Festa](LEIA-ME-SALA.md). Aqui está o que cada item faz.

**No alto do cartão**, a bolinha mostra a situação: **Fora da sala**, ou o seu papel (**Dono**, **Moderador**, **Convidado**) com **conectado**, **conectando…** ou **sem conexão**.

**Fora de uma sala:**

| Item | O que faz |
|---|---|
| **Endereço do Worker da sala** | O endereço do seu Worker, com `https://`. Depois de preenchido fica protegido; para mudar, **Trocar endereço** |
| **Nome na sala** | Como você aparece para os outros. Vazio, usa o apelido do aparelho. Link ou só símbolos não são aceitos |
| **Criar sala (sou o dono)** | Abre uma festa nova |
| **Entrar numa sala** + **Entrar** | Para entrar com o código de uma festa que já existe |

**Dentro de uma sala:**

| Item | Quem vê | O que faz |
|---|---|---|
| Código grande | Todos | O código da festa |
| Aparelhos conectados e **catálogo na sala** | Todos / dono e moderador | Quantos estão na festa e quantas versões foram para a sala |
| **Copiar link**, **Compartilhar**, **QR code** | Todos | Convidar |
| **Convidados podem pesquisar** | Dono | Liga a busca para os convidados |
| **Convidados podem navegar** | Dono | Mostra a lista do catálogo para eles |
| **Pedidos por pessoa** | Dono | 1 a 5, ou **Sem limite** |
| **Trocar código** | Dono | Todos saem e precisam do código novo; a fila continua |
| **Encerrar sala** | Dono | Termina a festa |
| **Sair da sala** | Todos | Só este aparelho sai. O dono volta como dono entrando de novo neste aparelho |

Para trocar o endereço do Worker, **saia da sala** primeiro: o campo só aparece fora dela.

Entrar na festa de outra pessoa pelo link **não muda** o seu endereço: o dela vale só enquanto você estiver na sala.

## Backup (só para você)

Cópia completa: músicas, versões, listas, histórico, notas e quantas vezes cantou. A linha pequena mostra a data do último backup e o tamanho do catálogo.

| Botão | O que faz |
|---|---|
| **Compartilhar** | Abre os apps do aparelho (Drive, WhatsApp, Quick Share…) para guardar o arquivo |
| **Importar** | Escolhe um arquivo e mostra o resumo antes de gravar |
| **Só salvar neste aparelho (Downloads)** | Salva o arquivo na pasta Downloads |

**Para importar um backup:**

1. Toque em **Importar** e escolha o arquivo.
2. Veja o resumo: **Novas** entram direto; nas **Diferentes**, você escolhe qual fica; as iguais não mudam.
3. Confirme. Nada é gravado antes disso.

Guarde o arquivo **fora** do aparelho. Um backup que só está no celular se perde junto com ele.

### Quando o mesmo código é de outra música

Se no arquivo o código `000001` é de uma música e no aparelho é de outra, o app avisa:

| Escolha | O que acontece |
|---|---|
| **Manter as duas** (já vem marcada) | A do arquivo entra com um código novo, e as listas e o histórico dela acompanham |
| **Aqui** | Fica a do aparelho; nada da outra entra |
| **No arquivo** | A do aparelho sai por inteiro (versões, histórico e lugar nas listas) e entra a do arquivo |

Quando é a **mesma** música com edições diferentes, as escolhas são **Aqui** ou **No arquivo**, com a mais recente já marcada.

## Exportar para outra pessoa

Gera um arquivo só com o catálogo, sem as suas notas, listas, histórico e códigos.

- **Escolher músicas…:** marque o que vai.
- **Exportar tudo:** o catálogo inteiro.

Passo a passo, inclusive o de quem recebe: [Trocar músicas com um amigo](MANUAL-DE-USO.md#8-trocar-músicas-com-um-amigo).

## Idiomas

São os idiomas que aparecem no cadastro e no filtro, cada um com a contagem de músicas.

- **Criar:** escreva em *Novo idioma* e toque em **Adicionar**.
- **Remover:** toque na lixeira. Só funciona em idioma criado por você **e** sem nenhuma música. Com a lixeira apagada, troque antes o idioma das músicas.
- **Sem idioma:** marcado, o filtro ganha a opção para achar músicas sem idioma.

Os idiomas são sincronizados entre os aparelhos.

## Fontes de dados online

Escolhe de onde o botão **Buscar online** (no cadastro) pode trazer informações. Marque as que quiser usar; na dúvida, deixe todas.

| Fonte | Boa para | Traz |
|---|---|---|
| MusicBrainz | Música em geral | Título, grafias do cantor, ano |
| Cover Art Archive | Música em geral | Capa de álbum |
| Deezer | Brasileira e ocidental | Título, cantor, ano, capa |
| iTunes (Apple) | Catálogo comercial | Título, cantor, ano, capa |
| Wikipédia / Wikidata | Músicas conhecidas | De qual filme, álbum ou série vem; ano; cantor |
| LRCLIB (lyrics.ovh de reserva) | Letras | Começo da letra |
| AnimeThemes | Aberturas e encerramentos de anime | Título, cantor, anime, ano, pôster |
| AniList | Anime | Anime, ano, pôster |
| Jikan (MyAnimeList) | Anime | Anime, ano, pôster |
| VocaDB | Vocaloid | Título em japonês e romaji, cantor, ano, imagem |

Desligar fontes que você não usa deixa a busca mais enxuta. A escolha vale só neste aparelho.

## Sincronizar com o GitHub

É o que guarda o seu catálogo e libera o cadastro. Primeira vez: [Manual de instalação](MANUAL-INSTALACAO.md#passo-4-instalar-no-celular-e-ligar-a-sincronização).

**No alto:** **Desligada**, **Ligada** ou **Com erro**.

| Item | O que faz |
|---|---|
| **Repositório de dados** | `SEU-USUARIO/karatube-dados` (sem `https://github.com/`). Depois de preenchido fica protegido; para mudar, **Trocar repositório** ([como funciona](#trocar-de-repositório)) |
| **Token de acesso** | A "senha" do repositório. Depois de guardado, o campo fica vazio de propósito; cole outro só para trocar |
| **Conectar e sincronizar** / **Salvar e sincronizar** | Grava o que você preencheu e sincroniza |
| **Sincronizar agora** | Sincroniza na hora |
| **Desconectar** | Desliga a sincronização neste aparelho. Pede confirmação. As músicas continuam no aparelho e o token guardado é apagado; o cadastro fica bloqueado até conectar de novo |
| Área de andamento | O passo atual, a contagem das capas e, no erro, **Tentar de novo** e **Copiar detalhes** |
| **Última sincronização** | Data e hora da última que deu certo |

**Repositório público:** o app avisa e só segue se você confirmar, porque músicas, listas e histórico ficariam visíveis para qualquer pessoa. Use um repositório **privado**.

**Código repetido:** se dois aparelhos criarem coisas com o mesmo código antes de sincronizar (duas versões novas da mesma música, por exemplo), o que sincronizar por último ganha um código novo. Nada se perde, e o cartão diz o que mudou.

### Trocar de repositório

1. Toque em **Trocar repositório** e confirme.
2. Escreva o novo repositório e o **token dele**. Deixe o token vazio só se o atual também tiver acesso.
3. Toque em **Continuar**. O app testa se consegue ler e gravar; se não conseguir, nada muda.
4. Escolha o que fazer:

| O novo repositório | Escolhas |
|---|---|
| Já tem músicas | **Juntar os dois**: música repetida (mesmo vídeo, ou mesmo título e cantor) vira uma só; música diferente com código igual ganha código novo **no que veio deste aparelho**, com listas, histórico e fila acompanhando. Anotações e etiquetas das repetidas são somadas |
| | **Usar o do novo repositório**: o aparelho fica só com o que está lá |
| Está vazio | **Enviar o meu catálogo** ou **Começar do zero** |

**Cancelar** mantém tudo como está. Antes de escolher, vale tocar em **Salvar backup antes (Downloads)**. O repositório antigo não é apagado nem alterado pela troca. Saia da sala do Modo Festa antes de trocar.

**Primeira conexão:** se o aparelho e o repositório já têm músicas, as mesmas escolhas aparecem na janela **Dois catálogos**, antes de qualquer coisa ser gravada. Depois de **Cancelar**, toque em **Sincronizar agora** para escolher.

A fila e os ajustes **não** são sincronizados.

## Este aparelho

Identifica o aparelho para que **dois aparelhos nunca criem o mesmo código**.

| Item | O que faz |
|---|---|
| **Apelido** | O nome deste aparelho, visto pelos outros (ex.: `Tablet da sala`) |
| **Faixa de códigos** | O intervalo de números que este aparelho usa. Faixas ocupadas aparecem bloqueadas, com o nome de quem as usa |
| **Próximo código** | O código que a próxima música cadastrada aqui vai receber |
| **Outros aparelhos cadastrados** | A lista dos demais, com a faixa de cada um. Aparece depois da sincronização |

**Preciso mexer?** Normalmente não. A faixa é escolhida sozinha na primeira sincronização. Se a sua já for de outro aparelho, o app troca e avisa.

**Mudar o apelido:** edite o campo e saia dele. Vai para os outros na próxima sincronização.

**Mudar a faixa:** escolha outra na lista. Vale **só para músicas novas**; as antigas ficam com o mesmo código.

**Remover um aparelho** (vendido, perdido, trocado ou repetido):

1. Em *Outros aparelhos cadastrados*, toque em **Remover** ao lado dele.
2. Confirme.
3. Deixe sincronizar (ou toque em **Sincronizar agora**).

O que o **Remover** faz e não faz:

- Faz: tira da lista e libera a faixa.
- **Não** apaga músicas.
- **Não** bloqueia o aparelho: se ele sincronizar de novo, volta para a lista. Para aparelho perdido, [apague o token dele no GitHub](PROBLEMAS.md#perdi-um-aparelho).

## Enviar para a TV

A instalação está no [Manual da TV](LEIA-ME-TV.md).

**No alto:** **Não pareada** ou **Pareada** com o nome da TV.

| Item | Quando aparece | O que faz |
|---|---|---|
| **Endereço do proxy** | Sempre | O endereço do seu proxy da TV (não é o da festa). Protegido depois de preenchido: **Trocar endereço** |
| Campo do código + **Parear** | Sem TV pareada | Liga este aparelho à TV, com os 12 dígitos |
| **Desparear** | Com TV pareada | Desfaz o pareamento neste aparelho |
| **Mostrar diagnóstico** | Com TV pareada | Abre as ferramentas para investigar problemas ([o que cada uma faz](LEIA-ME-TV.md#diagnóstico-da-tv)) |

## Botão de adicionar à fila

Troca o desenho do botão que põe a música na fila. Não muda o que ele faz.

1. Toque em **Mudar**.
2. Escolha **Lista com mais**, **Play com mais**, **Microfone com mais** ou **Nota com mais**.

O cartão fecha sozinho. Para sair sem mudar, **Fechar**.

## Organizar códigos

Renumera as músicas em sequência (000001, 000002, 000003…), tirando os buracos deixados por exclusões. O cartão só aparece com a sincronização funcionando, e mostra quantas músicas mudariam.

⚠️ **Não tem desfazer.** Códigos que você anotou ou imprimiu deixam de valer.

1. Sincronize **todos** os aparelhos.
2. Toque em **Mostrar opção de reorganizar** › **Reorganizar códigos**.
3. Leia o aviso, com exemplos do que muda, e confirme.
4. Sincronize os outros aparelhos **antes** de cadastrar neles.

Listas, histórico e fila acompanham os códigos novos.

**Na dúvida, não use.** Buracos na numeração não atrapalham nada.

## Armazenamento

Mostra se o Android pode apagar os dados do app sozinho quando faltar espaço.

- Se aparecer o botão **Pedir proteção dos dados**, toque nele. O navegador decide se concede; instalar o app na tela inicial costuma ajudar.
- Aviso em vermelho ("não está guardando os dados de forma segura"): o navegador está num modo limitado. Abra o app no Chrome, fora da aba anônima, e confira se o armazenamento do site não está bloqueado.

A proteção não vale contra você limpar os dados do site. Para isso, sincronização e backup.

## Versão do app

Mostra a versão e a data dela.

1. Toque em **Verificar atualização**.
2. Se houver versão nova, **Atualizar agora**. O app recarrega; os seus dados continuam.

Quem usa **fork** precisa antes do [Sync fork](MANUAL-INSTALACAO.md#manter-atualizado).

---

## Ajustes do gerenciador (computador)

O `gerenciador.html` tem menos cartões, porque não tem fila, TV nem festa: **Aparência**, **Este aparelho**, **Organizar códigos**, **Idiomas**, **Sincronizar com o GitHub**, **Fontes de dados online**, **Backup em arquivo** (**Salvar arquivo** e **Importar**), **Armazenamento** e **Gerenciador** (a versão; para atualizar um arquivo baixado, baixe o mais novo).
