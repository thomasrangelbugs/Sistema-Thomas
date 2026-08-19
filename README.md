# Sistema Thomas — painel CRUD local

Demonstração em página única de login local e gerenciamento de registros com criação, listagem, edição e exclusão.

## Estado do projeto

Aplicação web estática executada no navegador. O repositório não define etapa de instalação nem de compilação, salvo quando indicado abaixo.

## Funcionalidades

- Login demonstrativo
- CRUD de título e descrição
- Data de criação
- Contador de registros
- Sessão local
- Persistência no navegador

## Tecnologias

- HTML
- CSS e JavaScript incorporados
- localStorage
- sessionStorage

## Estrutura principal

- `Index.html — interface, estilos, autenticação e CRUD`

## Executar localmente

Não há dependências de pacote nem comando de build registrado para este projeto. Abra `Index.html` em um navegador moderno.

## Como usar

- Abra `Index.html` respeitando a letra maiúscula.
- Entre com `admin` / `admin123`.
- Cadastre, edite ou exclua registros.
- Use Sair para encerrar a sessão local.

## Dados e persistência

- Registros usam a chave `crud_items_example` no `localStorage`.
- A sessão usa `loggedUser` no `sessionStorage`.
- Limpar dados do navegador remove os registros.

## Testes

Não foi identificado script de teste automatizado. Valide manualmente os fluxos descritos em **Como usar**, em desktop e em viewport móvel.

## Publicação

O projeto não contém configuração de deploy. Sirva os arquivos estáticos preservando a estrutura de pastas e usando o arquivo de entrada indicado acima.

## Limitações e segurança

- O login é apenas visual: usuário e senha estão no código cliente.
- Não use para dados sensíveis ou produção.
- Não há backend, autorização real ou sincronização.


## Requisitos

- Navegador moderno (Chrome, Edge, Firefox ou Safari atualizado)
- Conexão com a internet apenas para recursos externos integrados, quando aplicável
## Repositório

[thomasrangelbugs/local-records-admin-panel](https://github.com/thomasrangelbugs/local-records-admin-panel)

## Autor

**Thomas Rangel Bugs** — [github.com/thomasrangelbugs](https://github.com/thomasrangelbugs)
