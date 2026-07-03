# My First Rails App

Aplicação de exemplo em Ruby on Rails com CRUD de carros (`make`, `model`, `year`).

As dependências foram atualizadas para **Ruby 3.3** e **Rails 8.1**, eliminando vulnerabilidades conhecidas do stack anterior (Ruby 2.6 / Rails 5.2).

## Versões

| Componente | Versão |
|------------|--------|
| Ruby       | 3.3.11 |
| Rails      | 8.1.x  |
| Banco      | SQLite3 |

## Requisitos

- Ruby 3.3+
- Bundler
- SQLite3

## Setup

```bash
bundle install
bin/rails db:prepare
```

No Windows, se os scripts em `bin/` não forem executáveis diretamente:

```bash
bundle exec rails db:prepare
```

## Como rodar

```bash
bin/rails server
```

Abra [http://localhost:3000](http://localhost:3000) (raiz redireciona para `/cars`) ou acesse `/cars` diretamente.

## Testes

```bash
bin/rails test
bin/rails test:system
```

Os system tests usam Chrome em modo headless via Selenium.

## Segurança das dependências

Para verificar se há vulnerabilidades conhecidas nas gems:

```bash
bundle exec bundle-audit check --update
```

O resultado esperado é `No vulnerabilities found`.
