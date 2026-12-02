# Roteiro — fiap-01-cantina-app

**Status: aguardando aprovação.**

App de cardápio e pedidos de uma cantina, com dados em memória.
Pacote: `br.com.fiap.cantina`.

## Telas
1. **Cardápio** — lista de produtos com filtro por categoria.
2. **Detalhe** — descrição, preço e quantidade.
3. **Carrinho** — itens, alteração de quantidade e total.
4. **Resumo** — confirmação do pedido.

## Fora deste projeto
API, banco de dados, login, pagamento, injeção de dependência.
O carrinho se perde quando o processo do app é encerrado: é a deixa para o projeto 3.

## Passos (um commit cada)

| Aula | Passo | Assunto | Resultado visível |
|---|---|---|---|
| 1 | 01 | Criação do projeto, estrutura, Gradle, `Activity` | App abre com um texto |
| 1 | 02 | Primeiros composables, `Modifier`, `@Preview` | Cartão de um produto |
| 2 | 03 | Layouts (`Row`, `Column`, `Box`), imagens e recursos | Cartão completo |
| 2 | 04 | Modelo de dados e `LazyColumn` | Cardápio rolável |
| 3 | 05 | Tema Material 3, cores, tipografia, modo escuro | App com identidade visual |
| 3 | 06 | `Scaffold`, `TopAppBar` e componentes | Estrutura de tela |
| 4 | 07 | Estado, recomposição, `remember`, `rememberSaveable` | Filtro por categoria |
| 4 | 08 | *State hoisting* e componentes reutilizáveis | Seletor de quantidade |
| 5 | 09 | Navegação com Navigation Compose (rotas tipadas) | Cardápio abre o detalhe |
| 6 | 10 | `ViewModel` e `StateFlow` | Estado sobrevive à rotação |
| 7 | 11 | Carrinho compartilhado entre telas | Adicionar, remover e total |
| 7 | 12 | Resumo do pedido, `Snackbar` e diálogo | Fluxo completo |
| 8 | 13 | Ciclo de vida, acessibilidade e acabamento | App revisado |
| 8 | 14 | README final, prints e portfólio | Projeto apresentável |
| 9 | — | Desafio sem passo a passo e defesa oral | Entrega do aluno |

## Desafio final (sugestão)
Adicionar uma tela de favoritos, com o estado em um `ViewModel`, sem roteiro.

## Decisões técnicas (propostas)
- **Navigation Compose** com rotas tipadas, por ser muito encontrado em projetos de
  mercado. Alternativa: Navigation 3, mais nova.
- `minSdk` 24 (definido pelo professor); `compileSdk` e `targetSdk` definidos ao criar o projeto.
- Imagens locais em `drawable` (carregar da internet fica para o projeto 2).
- Sem Hilt e sem testes automatizados neste projeto.

## Pronto quando
- Os 14 commits compilam, cada um com sua tag e seu README.
- O fluxo cardápio → detalhe → carrinho → resumo funciona no emulador.
