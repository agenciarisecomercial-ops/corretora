# Plano de Arrancada: como colocar o site no ar

São 4 arquivos:

| Arquivo | Para que serve |
|---|---|
| `index.html` | O site inteiro |
| `firebase-config.js` | As chaves do banco de dados (você preenche) |
| `firestore.rules` | Quem pode ler e escrever (você coloca os e-mails) |
| `LEIAME.md` | Este passo a passo |

Tudo é gratuito: Firebase no plano Spark, GitHub e Vercel no plano Hobby.

---

## Parte 1: Firebase (o banco de dados ao vivo)

1. Entre em **console.firebase.google.com** com sua conta Google e clique em **Criar projeto**. Dê um nome (ex.: `plano-arrancada`). Pode desligar o Google Analytics.
2. **Criar o banco:** no menu da esquerda, vá em **Firestore Database** e clique em **Criar banco de dados**.
   - Local: `southamerica-east1 (São Paulo)`.
   - Modo: **produção**.
3. **Colar as regras:** ainda no Firestore, abra a aba **Regras**.
   - Apague o que estiver lá e cole o conteúdo do arquivo `firestore.rules`.
   - Troque `EMAIL_DO_GABRIEL@gmail.com` e `EMAIL_DO_CALEBE@gmail.com` pelos e-mails Google de vocês dois.
   - Clique em **Publicar**.
4. **Ligar o login com Google:** no menu da esquerda, vá em **Authentication**.
   - Clique em **Vamos começar**, depois na aba **Método de login**.
   - Escolha **Google**, ative, escolha o e-mail de suporte e salve.
5. **Pegar as chaves:**
   - Clique na engrenagem (canto superior esquerdo), depois em **Configurações do projeto**.
   - Desça até **Seus apps** e clique no ícone **`</>`** (Web).
   - Dê um nome ao app e registre. Não marque o Firebase Hosting.
   - Vai aparecer um bloco `const firebaseConfig = { ... }`. Copie os valores para dentro do arquivo `firebase-config.js`, no lugar de cada `COLE_AQUI`.

## Parte 2: GitHub (onde o código fica guardado)

1. Entre em **github.com**, crie uma conta se ainda não tiver e clique em **New repository**.
2. Nome: `plano-arrancada`. Pode deixar **Private**. Clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file** (ou **Add file > Upload files**).
4. Arraste os arquivos `index.html`, `firebase-config.js`, `firestore.rules` e `LEIAME.md`, depois clique em **Commit changes**.

## Parte 3: Vercel (deixa o site online)

1. Entre em **vercel.com** clicando em **Continue with GitHub**.
2. Clique em **Add New... > Project** e importe o repositório `plano-arrancada`.
3. Configuração:
   - **Framework Preset:** `Other`.
   - Não precisa de comando de build.
   - Clique em **Deploy**.
4. Em uns 30 segundos sai o link, algo como `plano-arrancada.vercel.app`. Se quiser outro nome, mude em **Settings > Domains**.

## Parte 4: Autorizar o link da Vercel no Firebase (obrigatório)

Sem este passo, o login com Google dá erro.

1. No Firebase, vá em **Authentication > Settings > Authorized domains** (Configurações > Domínios autorizados).
2. Clique em **Adicionar domínio** e cole o endereço da Vercel, só o domínio, sem `https://`. Exemplo: `plano-arrancada.vercel.app`.

Pronto: abram o link, entrem com Google e marquem os passos. O que um marcar aparece na hora na tela do outro.

---

## Problemas comuns

- **Aviso "Falta configurar o Firebase":** o `firebase-config.js` ainda tem `COLE_AQUI`. Preencha e suba de novo no GitHub. A Vercel atualiza sozinha.
- **Erro "domínio não autorizado" ao entrar:** falta a Parte 4.
- **Aviso "Este e-mail não tem acesso":** o e-mail não está escrito igualzinho nas regras do Firestore. Use letras minúsculas e publique as regras de novo.
- **Para mudar algo no site:** edite o arquivo no GitHub (ícone de lápis) e salve. A Vercel publica a nova versão sozinha em segundos.
- **Abrindo o `index.html` direto do computador:** o login não funciona dessa forma. Teste sempre pelo link da Vercel.
