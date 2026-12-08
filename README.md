# Hora Atividade — CEDUP Hermann Hering

Sistema web (computador e celular) para o professor lançar, acompanhar e comprovar a **hora-atividade (HA)** conforme a legislação da SED/SC (Portaria nº 226/2022 consolidada, Portaria nº 3247/2024, Anexo II do ACT e tabelas 2025).

- Login com conta Google (Firebase Authentication).
- Dados na nuvem (Cloud Firestore), separados por professor, sincronizados entre aparelhos e salvos no aparelho quando estiver sem internet.
- Publicado pelo GitHub Pages.

## Arquivos

| Arquivo | Para que serve |
|---|---|
| `index.html` | O sistema inteiro (telas, cálculos da HA, legislação e matrizes curriculares). |
| `firebase-config.js` | Chaves do projeto Firebase. É o único arquivo que precisa ser preenchido. |
| `firestore.rules` | Regras de segurança para colar no Console do Firebase. |

## Configuração (uma vez)

### 1. GitHub Pages
Repositório › **Settings** › **Pages** › em *Branch* escolha `main` e a pasta `/ (root)` › **Save**.
O endereço fica: `https://profjorgerg-gif.github.io/<nome-do-repositório>/`.

### 2. Projeto no Firebase
1. Acesse <https://console.firebase.google.com> e clique em **Criar um projeto** (ex.: `hora-atividade-cedup`). O Google Analytics pode ficar desativado.
2. **Authentication** › **Vamos começar** › **Método de login** › **Google** › ativar › escolher o e-mail de suporte › **Salvar**.
3. **Authentication** › **Configurações** › **Domínios autorizados** › **Adicionar domínio** › `profjorgerg-gif.github.io`.
4. **Firestore Database** › **Criar banco de dados** › local `southamerica-east1 (São Paulo)` › **modo de produção**.
5. **Firestore Database** › **Regras** › apague o conteúdo, cole todo o arquivo `firestore.rules` › **Publicar**.
6. **Configurações do projeto** (engrenagem) › **Seus apps** › ícone **</>** (Web) › apelido `hora-atividade` (sem Hosting) › **Registrar app**. Copie os valores de `firebaseConfig`.

### 3. Preencher as chaves
No GitHub, abra `firebase-config.js` › lápis (**Edit**) › troque cada `COLE_AQUI` pelo valor correspondente › **Commit changes**.

### 4. Primeiro acesso
Abra o endereço do sistema e entre com o Google. **O primeiro usuário vira administrador.** Os próximos ficam "aguardando aprovação" e aparecem em *Configurações › Usuários do sistema*.

### 5. Trazer os dados
*Configurações › Importar e cópia de segurança*: cole o backup JSON copiado do protótipo e toque em **Restaurar**, ou carregue os 96 lançamentos da planilha 2026. Depois cadastre as aulas pela **matriz curricular**.

## Atualizações
Novas versões trocam apenas o `index.html`. O `firebase-config.js` não precisa ser alterado de novo.
