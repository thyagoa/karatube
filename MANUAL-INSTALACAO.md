# Manual de instalação (primeira vez)

Para quem nunca instalou o KaraTube. Siga na ordem. No fim, você terá o app no celular, ligado à sua área de dados, com a primeira música cadastrada.

**Tempo:** uns 20 minutos. **Custo:** nada. **Não precisa saber programar.**

> Dica: faça os passos 1 a 3 no **computador**, se tiver um. É mais confortável. O passo 4 é no celular.

## Antes de começar: o que é o quê

| Palavra | O que quer dizer |
|---|---|
| **GitHub** | Um site gratuito onde o seu catálogo vai ficar guardado |
| **Repositório** | Uma "pasta" sua dentro do GitHub |
| **Repositório de dados** | A pasta **privada** onde ficam as suas músicas |
| **Token** | Uma senha especial que deixa o app gravar **só** nessa pasta |
| **Fork** | Uma cópia do app dentro da sua conta (opcional no começo) |

O repositório de dados e o token são **obrigatórios**: sem eles o app não deixa cadastrar músicas. É assim que celular, tablet e computador nunca criam o mesmo código.

## Escolha como ter o app

| | **Opção A: usar o app que já está no ar** | **Opção B: ter a sua cópia (fork)** |
|---|---|---|
| Endereço | `thyagoa.github.io/karatube` | `SEU-USUARIO.github.io/karatube` |
| Atualizações | Chegam sozinhas | Você precisa clicar em **Sync fork** |
| Modo Festa | Precisa do fork mesmo assim, para instalar o Worker pelo site | Já fica pronto para isso |
| Indicado para | Quem quer o mais simples | Quem quer independência ou vai fazer festas |

Nos dois casos, **os seus dados são só seus**. Na dúvida, comece pela opção A: dá para fazer o fork depois.

---

## Passo 1: criar a conta no GitHub

Se já tem conta, vá para o passo 2.

1. Abra <https://github.com/signup>.
2. Informe e-mail, senha e um nome de usuário. Anote o **nome de usuário**: você vai usá-lo adiante.
3. Confirme o e-mail pela mensagem que o GitHub enviar. Sem confirmar, alguns passos não funcionam.

**Só para a opção B (fork):**

1. Abra <https://github.com/thyagoa/karatube> e clique em **Fork** (no alto, à direita) › **Create fork**.
2. Na **sua** cópia, abra **Settings** (a aba do repositório, não a da sua conta) › **Pages**.
3. Em *Build and deployment* › *Source*, escolha **Deploy from a branch**.
4. Em *Branch*, escolha **main** e a pasta **/ (root)**. Clique em **Save**.
5. Espere alguns minutos e atualize a página: o GitHub mostra o endereço do seu app.

✅ **Deu certo se** o endereço `https://SEU-USUARIO.github.io/karatube/` abrir o KaraTube.

## Passo 2: criar o repositório de dados

1. Abra <https://github.com/new>.
2. Em *Repository name*, escreva `karatube-dados`.
3. Marque **Private**. Isso é importante: é o seu catálogo.
4. Ligue a opção **Add a README file**.
5. Clique em **Create repository**.

✅ **Deu certo se** aparecer a página do repositório com o selo **Private** ao lado do nome.

> O repositório de dados é **outro**, separado do fork. O fork (`karatube`) tem o app; o de dados (`karatube-dados`) tem as suas músicas.

## Passo 3: gerar o token

O token é mostrado **uma única vez**. Deixe um lugar pronto para colar (um bloco de notas no próprio aparelho).

1. Clique na sua foto (alto, à direita) › **Settings**.
2. No fim do menu da esquerda, **Developer settings**.
3. **Personal access tokens** › **Fine-grained tokens** › **Generate new token**.
4. *Token name*: `KaraTube celular`.
5. *Expiration*: escolha o prazo mais longo que aceitar (por exemplo, 1 ano). Anote a data: depois dela você terá de gerar outro.
6. *Repository access*: **Only select repositories** › selecione **karatube-dados**.
7. *Permissions* › permissões de repositório (**Repository permissions**) › adicione **Contents** e escolha **Read and write**. Não marque mais nada (o GitHub acrescenta *Metadata* sozinho, e tudo bem).
8. Clique em **Generate token** e copie o texto que começa com `github_pat_`.

✅ **Deu certo se** você copiou um texto longo começando com `github_pat_`.

⚠️ O token é uma senha. Não mande por mensagem, não publique e não cole em outro lugar que não seja o app.

## Passo 4: instalar no celular e ligar a sincronização

**Instalar:**

1. No celular, abra o **Chrome** no endereço do app (opção A ou B).
2. Toque no menu **⋮** › **Adicionar à tela inicial** (ou **Instalar app**). Se o Chrome oferecer **Criar atalho**, pode usar.
3. Abra o KaraTube pelo ícone novo.

**Primeira abertura:**

1. Em *Apelido do aparelho*, escreva um nome (ex.: `Celular da Ana`).
2. Toque em **Continuar**.

**Ligar a sincronização:**

1. Toque em **Ajustes** e procure o cartão **Sincronizar com o GitHub**.
2. Em *Repositório de dados*, escreva `SEU-USUARIO/karatube-dados`, trocando `SEU-USUARIO` pelo seu nome de usuário. É só isso: **sem** `https://github.com/`.
3. Em *Token de acesso*, cole o token.
4. Toque em **Conectar e sincronizar**.

✅ **Deu certo se** o cartão mostrar **Ligada**, com a bolinha verde, e a mensagem **Tudo em dia**.

❌ Deu erro? Veja [problemas na sincronização](PROBLEMAS.md#sincronização-e-token).

## Passo 5: cadastrar a primeira música

1. No app do YouTube, abra um vídeo de karaokê › **Compartilhar** › **Copiar link**.
2. No KaraTube, toque em **Cadastrar** e cole o link no campo da URL. O título e o canal se preenchem.
3. Confira título, cantor e idioma.
4. Toque em **Salvar**.
5. No catálogo, toque no botão de fila da música e, na fila, em **Abrir no YouTube**.

🎤 **Pronto, o KaraTube está funcionando.**

---

## Outro aparelho (tablet, segundo celular)

1. Gere **outro token** (passo 3), com outro nome, por exemplo `KaraTube tablet`. Assim, se perder um aparelho, você cancela só o dele.
2. Faça o passo 4 no novo aparelho, com o **mesmo** repositório de dados.
3. Se o aparelho **já tinha músicas**, abre a janela **Dois catálogos**: toque em **Juntar os dois** ([o que cada escolha faz](MANUAL-AJUSTES.md#trocar-de-repositório)).

✅ **Deu certo se** o catálogo aparecer igual nos dois aparelhos.

Cada aparelho recebe sozinho uma faixa de códigos diferente (o 1º usa `000001–099999`, o 2º `100000–199999`…). Dá para ver em [**Ajustes › Este aparelho**](MANUAL-AJUSTES.md#este-aparelho).

## Computador (gerenciador)

Para cadastrar com teclado e tela grande.

1. Abra o endereço do app terminando em `gerenciador.html` (ex.: <https://thyagoa.github.io/karatube/gerenciador.html>).
2. Informe o apelido, o repositório de dados e um token (gere um para o computador).
3. Clique em **Conectar e sincronizar**.

## Já tenho um backup do KaraTube

Faça os passos 1 a 4 e depois **Ajustes › Backup (só para você) › Importar**. Com a sincronização ligada, o catálogo sobe para o seu GitHub.

Um catálogo grande, com muitas capas, demora na **primeira** sincronização. Deixe o app em primeiro plano, com a tela ligada, e acompanhe o andamento no cartão da sincronização.

---

## Manter atualizado

**Quem usa a opção A:** no app, **Ajustes › Versão do app › Verificar atualização › Atualizar agora**.

**Quem tem fork (opção B):** são duas etapas, nesta ordem.

1. No GitHub, abra o **seu** fork. Clique em **Sync fork** (acima da lista de arquivos) › **Update branch**.
2. Espere uns minutos e, no app, **Ajustes › Versão do app › Verificar atualização › Atualizar agora**.

Se o botão disser que o seu fork já está em dia (*This branch is up to date*), não há novidade.

⚠️ Não edite arquivos no seu fork, a não ser que saiba o que está fazendo: mudanças suas podem impedir a atualização.

## Cuidados

- Mantenha o repositório de dados **privado**.
- Perdeu um aparelho? Em *Developer settings*, apague o token dele.
- Limpar os dados do site no navegador apaga a cópia do aparelho. Com a sincronização ligada, ela volta quando você conectar de novo.
- A **fila** e os **ajustes** são de cada aparelho: não sincronizam.

## Onde fica cada coisa

| O quê | Onde |
|---|---|
| Músicas, versões, listas, histórico, idiomas | No aparelho e em `catalogo.json` no repositório de dados |
| Capas | Pasta `capas/` no repositório de dados |
| Aparelhos e faixas de códigos | `dispositivos.json` no repositório de dados |
| Segredo dos moderadores do Modo Festa | `sala.json` no repositório de dados |
| Canais baixados no listador | Pasta `youtube/` no repositório de dados |
| Fila, ajustes e token | Só no aparelho |

## Próximos passos

- [Manual de uso](MANUAL-DE-USO.md)
- [Manual dos Ajustes](MANUAL-AJUSTES.md): o que faz cada opção
- [Mandar os vídeos para a TV](LEIA-ME-TV.md)
- [Fazer uma festa](LEIA-ME-SALA.md)
