# Controle de Finanças

Aplicativo Android de controle financeiro pessoal para cadastro de contas e transações, com detalhamento de contas e relatórios. A especificação do trabalho está em `EspecificacaoProjeto/descricao_trabalho_sdm_gerenciador_financeiro.pdf`.

## Funcionalidades

- Cadastro e detalhamento de contas
- Registro de transações
- Categorias de transações
- Relatórios

## Stack

- Java
- Android (compileSdk/targetSdk 28, minSdk 22)
- SQLite local, com DAOs e `SQLiteHelper` no pacote `data`
- Android Gradle Plugin 3.2.1
- Bibliotecas de interface e gráficos, incluindo MPAndroidChart e AnyChart

## Estrutura

- `app/src/main/java/br/edu/ifsp/controlefinancas/activity/activity/` — telas do app (`MainActivity`, `ContaInfo`, `TransacaoActivity`, `ContaDetalhes` e `RelatoriosActivity`)
- `app/src/main/java/br/edu/ifsp/controlefinancas/activity/model/` — modelos `Conta`, `Categoria`, `Transacao` e `TransacaoInfo`
- `app/src/main/java/br/edu/ifsp/controlefinancas/activity/data/` — persistência SQLite (`ContaDAO`, `CategoriaDAO`, `TransacaoDAO` e `SQLiteHelper`)
- `EspecificacaoProjeto/` — documento de especificação do projeto

## Como rodar

Pré-requisitos: Android Studio/JDK compatíveis com o Android Gradle Plugin 3.2.1 usado pelo projeto e Android SDK 28.

1. Abra o projeto na raiz do repositório no Android Studio.
2. Execute o módulo `app` em um emulador/dispositivo ou rode:

```bash
./gradlew assembleDebug
```
