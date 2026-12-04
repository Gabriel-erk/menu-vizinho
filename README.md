# Menu Vizinho

O **Menu Vizinho** é um projeto de sistema de pedidos desenvolvido para um estabelecimento alimentício, com o objetivo de permitir que clientes consultem produtos, visualizem ofertas e cupons e realizem pedidos por meio de uma aplicação web ou aplicativo mobile.

O projeto é composto por duas aplicações integradas:

- **Fullstack:** aplicação web desenvolvida com Laravel, responsável pelas páginas do estabelecimento, gerenciamento administrativo e disponibilização de uma API REST.
- **Mobile:** aplicativo desenvolvido com Flutter, que consome a API do Laravel para apresentar informações e funcionalidades aos usuários.

## Funcionalidades

### Aplicação Web

- **Cardápio digital:** visualização de produtos organizados por categorias e subcategorias.
- **Detalhes dos produtos:** apresentação de imagens, descrições, preços e informações nutricionais.
- **Adicionais:** possibilidade de associar complementos aos produtos.
- **Carrinho de compras:** adição, remoção e gerenciamento de produtos e ofertas.
- **Cupons:** gerenciamento e disponibilização de cupons de desconto.
- **Ofertas:** cadastro e exibição de produtos em oferta.
- **Autenticação:** cadastro e login de usuários.
- **Métodos de pagamento:** gerenciamento das formas de pagamento cadastradas pelos usuários.
- **Pedidos e vendas:** registro e gerenciamento de vendas e acompanhamento dos pedidos.
- **Painel administrativo:** gerenciamento de usuários, produtos, categorias, subcategorias, adicionais, banners, cupons, ofertas, pagamentos e vendas.
- **Informações do estabelecimento:** páginas institucionais, como sobre, política de privacidade e regras dos cupons.

### Aplicativo Mobile

- Tela de autenticação de usuários.
- Visualização do cardápio e dos produtos.
- Exibição de detalhes dos produtos e seus adicionais.
- Consulta de ofertas e cupons.
- Visualização de informações sobre o estabelecimento.
- Consulta da política de privacidade.

O aplicativo utiliza requisições HTTP para obter informações disponibilizadas pela API Laravel.

## Tecnologias utilizadas

### Backend e aplicação Web

- PHP 8.2+
- Laravel 11
- Laravel Sanctum
- Eloquent ORM
- SQLite (configuração padrão)
- Blade
- HTML5
- CSS3
- JavaScript

### Aplicativo Mobile

- Flutter
- Dart
- Provider
- HTTP
- Intl
- Carousel Slider

### Ferramentas e gerenciamento

- Composer
- NPM
- Vite
- Git

## Estrutura do projeto

O repositório está organizado em duas pastas principais:

```text
menu-vizinho/
│
├── fullstack/
│   ├── app/
│   │   ├── Http/
│   │   │   └── Controllers/
│   │   │       └── Api/
│   │   ├── Models/
│   │   └── Providers/
│   │
│   ├── bootstrap/
│   ├── config/
│   ├── database/
│   │   ├── migrations/
│   │   ├── factories/
│   │   └── seeders/
│   │
│   ├── public/
│   │   ├── css/
│   │   ├── img/
│   │   └── js/
│   │
│   ├── resources/
│   │   ├── css/
│   │   ├── js/
│   │   └── views/
│   │
│   ├── routes/
│   │   ├── api.php
│   │   └── web.php
│   │
│   ├── composer.json
│   └── package.json
│
└── mobile/
    ├── android/
    ├── ios/
    ├── lib/
    │   ├── controller/
    │   ├── view/
    │   └── main.dart
    │
    ├── assets/
    ├── fonts/
    └── pubspec.yaml
```

### Organização do Backend

O backend segue a estrutura MVC disponibilizada pelo Laravel:

- **Models:** representam as entidades e os relacionamentos do banco de dados.
- **Controllers:** recebem as requisições e concentram a lógica responsável pelas operações do sistema.
- **Views:** arquivos Blade responsáveis pela interface da aplicação web.
- **Migrations:** definem a estrutura das tabelas do banco de dados.
- **Seeders:** permitem inserir dados iniciais no banco.
- **Routes:** definem os caminhos e as operações disponíveis na aplicação web e na API.

### Organização do Mobile

O aplicativo Flutter possui uma organização separada entre:

- **controller:** responsável pela lógica de comunicação e autenticação.
- **view:** contém as telas e os componentes visuais do aplicativo.
- **main.dart:** ponto de entrada da aplicação e configuração inicial do Provider.

## API REST

O Laravel disponibiliza uma API REST para comunicação com o aplicativo mobile e outros possíveis consumidores.

Os endpoints estão organizados em `fullstack/routes/api.php`.

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/login` | Autenticação do usuário |
| POST | `/api/logout` | Encerramento da sessão |
| GET | `/api/user` | Consulta do usuário autenticado |
| GET | `/api/produtos` | Listagem de produtos |
| GET | `/api/cardapio` | Consulta do cardápio |
| GET | `/api/produtos/visualizar/{id}` | Detalhes de um produto |
| GET | `/api/categorias` | Listagem de categorias |
| GET | `/api/subCategorias` | Listagem de subcategorias |
| GET | `/api/adicionais` | Listagem de adicionais |
| GET | `/api/ofertas` | Listagem de ofertas |
| GET | `/api/cupom` | Listagem de cupons |
| GET | `/api/loja` | Informações do estabelecimento |
| GET | `/api/loja/politica` | Política de privacidade |
| GET | `/api/loja/sobre` | Informações sobre o estabelecimento |
| GET | `/api/banner` | Listagem de banners |

Além dos endpoints apresentados, existem operações de criação, atualização, exclusão e visualização individual para diferentes recursos, como produtos, categorias, subcategorias, adicionais, ofertas, cupons, usuários, pagamentos e banners.

As rotas completas podem ser consultadas no arquivo `fullstack/routes/api.php`.

## Como executar o projeto

### 1. Clonar o repositório

```bash
git clone https://github.com/Gabriel-erk/menu-vizinho.git

cd menu-vizinho
```

### 2. Configurar o Backend

Acesse a pasta da aplicação Laravel:

```bash
cd fullstack
```

Instale as dependências:

```bash
composer install
```

Crie o arquivo de ambiente a partir do modelo:

```bash
cp .env.example .env
```

Gere a chave da aplicação:

```bash
php artisan key:generate
```

O projeto utiliza SQLite como configuração padrão. Crie o arquivo do banco de dados:

```bash
touch database/database.sqlite
```

Execute as migrations e os seeders:

```bash
php artisan migrate --seed
```

Crie o link simbólico para os arquivos armazenados:

```bash
php artisan storage:link
```

Inicie o servidor Laravel:

```bash
php artisan serve
```

Por padrão, a aplicação estará disponível em:

```text
http://127.0.0.1:8000
```

### 3. Executar o Frontend Web

Caso seja necessário instalar e compilar os recursos gerenciados pelo Vite, execute dentro da pasta `fullstack`:

```bash
npm install
```

Para iniciar o ambiente de desenvolvimento:

```bash
npm run dev
```

Para gerar os arquivos de produção:

```bash
npm run build
```

### 4. Configurar o aplicativo Mobile

Abra outro terminal e acesse a pasta do aplicativo:

```bash
cd mobile
```

Instale as dependências do Flutter:

```bash
flutter pub get
```

**Configure o endereço da API:**

O aplicativo possui endereços de API definidos diretamente no código, atualmente utilizando o IP `10.56.46.42`.

Para executar o aplicativo em outro ambiente, será necessário localizar e substituir esses endereços pelo IP da máquina que está executando o servidor Laravel.

Também é importante garantir que o dispositivo ou emulador consiga acessar o servidor pela rede.

Por fim, execute:

```bash
flutter run
```

## Objetivos de aprendizagem

O desenvolvimento do Menu Vizinho proporcionou a aplicação prática de conhecimentos relacionados ao desenvolvimento web e mobile, incluindo:

- Desenvolvimento de aplicações utilizando o padrão MVC.
- Criação e organização de APIs REST.
- Integração entre aplicações desenvolvidas com tecnologias diferentes.
- Manipulação de banco de dados por meio do Eloquent ORM.
- Implementação de operações CRUD.
- Autenticação de usuários e utilização do Laravel Sanctum.
- Gerenciamento de relacionamentos entre entidades.
- Desenvolvimento de interfaces com Blade e Flutter.
- Gerenciamento de estado com Provider.
- Comunicação entre aplicações por meio de requisições HTTP.

## Autor

Desenvolvido por **Gabriel Erick**.

[GitHub](https://github.com/Gabriel-erk)
