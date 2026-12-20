# CT Pampa – Controle

Aplicativo web para controlar os membros, as mensalidades e o caixa do Centro de Treinamento Pampa.

- **Site:** publicado de graça pelo GitHub Pages.
- **Dados:** ficam no Firebase (Cloud Firestore), do Google, no plano gratuito Spark.
- **Login:** feito com a conta Google. Só os e-mails liberados nas regras de segurança conseguem ver os dados.
- **Conexão:** o acesso inicial precisa de internet para validar sua conta. Em caso de perda de conexão, mantenha a página aberta até sincronizar. Não é utilizado cache persistente de dados pessoais.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | O aplicativo inteiro (telas, cálculos e visual). |
| `config.js` | Configuração do seu projeto Firebase, já preenchida. |
| `firestore.rules` | Modelo das regras de segurança. Elas são coladas no console do Firebase, não ficam valendo por estarem aqui. |
| `README.md` | Este guia. |

> ⚠️ **Nunca envie para o GitHub o arquivo `dados-ctpampa.json` nem os backups.** O repositório é público e esses arquivos têm nomes e SARAMs. Eles só servem para importar dentro do app.

---

## Instalação (uma vez só, cerca de 20 minutos)

Os nomes dos botões do Firebase e do GitHub podem mudar um pouco com o tempo, mas o caminho é este.

### 1. Criar o projeto no Firebase

1. Entre em **https://console.firebase.google.com** com a sua conta Google.
2. Clique em **Criar um projeto** e dê o nome `ctpampa`.
3. Quando perguntar sobre o Google Analytics, pode **desativar**. Ele não é necessário.
4. Espere terminar e clique em **Continuar**.

O plano gratuito (Spark) já vem ativado e não pede cartão de crédito.

### 2. Ativar o login com Google

1. No menu da esquerda, abra **Criação → Authentication** e clique em **Vamos começar**.
2. Na aba **Método de login**, escolha **Google**, ative a chave, selecione o seu e-mail de suporte e clique em **Salvar**.

### 3. Criar o banco de dados

1. No menu da esquerda, abra **Criação → Firestore Database** e clique em **Criar banco de dados**.
2. Escolha a edição **Standard**, se o Firebase perguntar.
3. Em local, escolha **southamerica-east1 (São Paulo)**. Esse local não pode ser trocado depois.
4. Escolha **Iniciar no modo de produção** e clique em **Criar**.

### 4. Colar as regras de segurança

1. Ainda em **Firestore Database**, abra a aba **Regras**.
2. Apague o que estiver lá e cole o conteúdo do arquivo `firestore.rules`.
3. Troque `SEU_EMAIL@gmail.com` pelo seu e-mail do Google. Não publique um arquivo com o seu e-mail real no GitHub.
4. Clique em **Publicar**.

### 5. Pegar a configuração do Firebase

1. Clique na engrenagem ⚙️ ao lado de **Visão geral do projeto** e entre em **Configurações do projeto**.
2. Em **Seus apps**, clique no ícone **`</>`** (Web).
3. Dê o apelido `ctpampa`, **não** marque o Firebase Hosting e clique em **Registrar app**.
4. Vai aparecer um bloco de código com `const firebaseConfig = { apiKey: "...", ... }`. A configuração deste pacote já está preenchida para o projeto `controle-ct-pampa`. Não é preciso editar o arquivo.

### 6. Publicar o site no GitHub

1. Crie uma conta gratuita em **https://github.com**, se ainda não tiver.
2. Clique em **+ → New repository**. Nome: `ctpampa`. Deixe como **Public** e clique em **Create repository**.
3. Na página do repositório, clique em **uploading an existing file**.
4. Arraste os arquivos `index.html`, `config.js` (já preenchido), `firestore.rules` e `README.md`. Depois clique em **Commit changes**.
5. Vá em **Settings → Pages**. Em **Source**, escolha **Deploy from a branch**. Em **Branch**, escolha `main` e `/ (root)`, e clique em **Save**.
6. Espere de 1 a 2 minutos. O endereço do site vai aparecer no topo dessa página, no formato **`https://SEU-USUARIO.github.io/ctpampa/`**.

> O GitHub Pages é gratuito para repositórios públicos. Ficar público não expõe os dados: no repositório só estão o código e a configuração do Firebase, que foi feita para ser pública. Os dados ficam no Firebase, protegidos pelas regras do passo 4.

### 7. Autorizar o endereço do site no Firebase

1. No Firebase, abra **Authentication → Configurações → Domínios autorizados**.
2. Clique em **Adicionar domínio** e digite `SEU-USUARIO.github.io` (sem `https://` e sem `/ctpampa`).

### 8. Entrar e importar os dados

1. Abra o endereço do site e clique em **Entrar com Google**.
2. O app vai mostrar **Banco de dados vazio**. Clique em **Importar backup (.json)** e escolha o arquivo `dados-ctpampa.json`.
3. Confira os números do Painel. Em novembro/2026 devem aparecer 83 membros, 35 aptos e R$ 1.950,08 recebidos.

### 9. Colocar o atalho no celular

- **iPhone (Safari):** botão Compartilhar → **Adicionar à Tela de Início**.
- **Android (Chrome):** menu ⋮ → **Adicionar à tela inicial**.

---

## Uso no dia a dia

- **Liberar ou tirar uma pessoa:** edite a condição de e-mail em Firestore Database → Regras e clique em **Publicar**. A pessoa entra com a conta Google dela.
- **Backup:** em **Ajustes → Baixar backup (.json)**. Guarde no seu Google Drive ou no computador, de vez em quando.
- **Planilha:** em **Ajustes → Baixar planilha .xlsx**, sempre que precisar.

## Como alterar o app

1. No GitHub, abra o arquivo `index.html` e clique no lápis ✏️ (**Edit this file**).
2. Faça a alteração e clique em **Commit changes**.
3. Em 1 ou 2 minutos o site está atualizado. Se o celular continuar mostrando a versão antiga, recarregue a página.

Alterar o código não mexe nos dados: eles continuam no Firebase.

## Limites do plano gratuito

O plano Spark permite 50 mil leituras e 20 mil gravações por dia no Firestore, além de 1 GiB de dados guardados. Cada vez que alguém abre o app, ele lê todos os registros. Com algumas centenas de registros e algumas pessoas usando, o consumo fica muito abaixo desse limite. Se um dia passar, o Firebase só bloqueia até o dia seguinte. Nunca cobra nada sem que você cadastre um cartão.
