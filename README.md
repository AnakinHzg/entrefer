# EntreFerragens - E-commerce Laravel

Sistema de e-commerce completo desenvolvido em Laravel para a loja de ferragens EntreFerragens.

## 🚀 Funcionalidades

### 🛒 E-commerce Completo
- **Catálogo de Produtos**: Listagem com filtros, busca e paginação
- **Carrinho de Compras**: Adicionar, atualizar, remover e limpar itens
- **Sistema de Pedidos**: Checkout completo com cálculo de valores
- **Avaliações**: Sistema de avaliações com estrelas (1-5)
- **Categorias**: Organização de produtos por categorias

### 👤 Autenticação e Usuários
- **Cadastro/Login**: Sistema completo de autenticação
- **Perfil de Usuário**: Gerenciamento de dados pessoais
- **Histórico de Pedidos**: Visualização de pedidos anteriores

### 🔐 Painel Administrativo
- **Dashboard**: Estatísticas e gráficos de vendas
- **Gerenciamento de Produtos**: CRUD completo com upload de imagens
- **Controle de Estoque**: Alertas de estoque baixo
- **Gerenciamento de Pedidos**: Visualização e controle de status
- **Moderação de Avaliações**: Aprovação/rejeição de comentários
- **Gerenciamento de Usuários**: Controle de usuários e permissões

### 🗺️ Recursos Especiais
- **Mapa Interativo**: Integração com Leaflet para localização da loja
- **Página Institucional**: História da empresa e informações de contato
- **Design Responsivo**: Interface adaptável para desktop e mobile
- **Cores Personalizadas**: Esquema amarelo e cinza conforme solicitado

## 🛠️ Tecnologias Utilizadas

- **Backend**: Laravel 10.x
- **Frontend**: Bootstrap 5, JavaScript ES6
- **Banco de Dados**: MySQL
- **Mapas**: Leaflet.js
- **Gráficos**: Chart.js
- **Ícones**: Bootstrap Icons
- **Autenticação**: Laravel UI

## 📋 Pré-requisitos

- PHP 8.1 ou superior
- Composer
- MySQL 5.7 ou superior
- Node.js e NPM (para compilar assets)

## 🚀 Instalação

1. **Clone o repositório**
   ```bash
   git clone <url-do-repositorio>
   cd entreferragens
   ```

2. **Instale as dependências do PHP**
   ```bash
   composer install
   ```

3. **Instale as dependências do Node.js**
   ```bash
   npm install
   ```

4. **Configure o ambiente**
   ```bash
   cp .env.example .env
   php artisan key:generate
   ```

5. **Configure o banco de dados no arquivo .env**
   ```env
   DB_CONNECTION=mysql
   DB_HOST=127.0.0.1
   DB_PORT=3306
   DB_DATABASE=entreferragens
   DB_USERNAME=root
   DB_PASSWORD=
   ```

6. **Execute as migrations e seeders**
   ```bash
   php artisan migrate --seed
   ```

7. **Compile os assets**
   ```bash
   npm run build
   ```

8. **Inicie o servidor**
   ```bash
   php artisan serve
   ```
   9. 8. **Inicie a loja** 
$ rm -rf public/storage

$ mv public/storage public/storage_backup

php artisan storage:link



php artisan view:clear
php artisan cache:clear
## 👥 Usuários Padrão

### Administrador
- **Email**: admin@entreferragens.com
- **Senha**: admin123
- **Permissões**: Acesso total ao painel administrativo

### Cliente de Teste
- **Email**: cliente@teste.com
- **Senha**: 123456
- **Permissões**: Usuário comum com acesso ao e-commerce

## 📁 Estrutura do Projeto

```
entreferragens/
├── app/
│   ├── Http/Controllers/
│   │   ├── Admin/           # Controllers do painel admin
│   │   ├── CartController.php
│   │   ├── ProductController.php
│   │   ├── OrderController.php
│   │   └── ReviewController.php
│   ├── Models/              # Modelos Eloquent
│   └── ...
├── database/
│   ├── migrations/          # Migrations do banco
│   └── seeders/            # Seeders com dados iniciais
├── resources/
│   ├── views/
│   │   ├── admin/          # Views do painel admin
│   │   ├── products/       # Views de produtos
│   │   ├── cart/           # Views do carrinho
│   │   └── layouts/        # Layouts base
│   └── ...
├── routes/
│   └── web.php             # Rotas da aplicação
└── public/
    ├── js/                 # JavaScript customizado
    └── css/                # CSS customizado
```

## 🎨 Design e Cores

O projeto utiliza um esquema de cores personalizado:
- **Amarelo Primário**: #FFC107
- **Cinza Primário**: #6C757D
- **Cinza Escuro**: #343A40
- **Cinza Claro**: #F8F9FA

## 📱 Responsividade

O sistema é totalmente responsivo e funciona perfeitamente em:
- Desktop (1200px+)
- Tablet (768px - 1199px)
- Mobile (até 767px)

## 🔧 Configurações Importantes

### Upload de Imagens
- As imagens são armazenadas em `storage/app/public/products/`
- Execute `php artisan storage:link` para criar o link simbólico

### Configuração do Mapa
- O mapa está configurado para São Paulo - Centro
- Coordenadas: -23.5505, -46.6333
- Personalize as coordenadas no arquivo `resources/views/about.blade.php`

### E-mails (Opcional)
Configure o SMTP no arquivo `.env` para envio de e-mails:
```env
MAIL_MAILER=smtp
MAIL_HOST=smtp.gmail.com
MAIL_PORT=587
MAIL_USERNAME=seu-email@gmail.com
MAIL_PASSWORD=sua-senha
MAIL_ENCRYPTION=tls
```

## 🚀 Deploy em Produção

1. **Configure o servidor web** (Apache/Nginx)
2. **Configure o banco de dados** de produção
3. **Execute as migrations** em produção
4. **Configure as permissões** das pastas storage e bootstrap/cache
5. **Configure o SSL** para HTTPS
6. **Configure o cache** para melhor performance:
   ```bash
   php artisan config:cache
   php artisan route:cache
   php artisan view:cache
   ```

## 📞 Suporte

Para dúvidas ou suporte técnico:
- **Email**: contato@entreferragens.com
- **Telefone**: (11) 3456-7890
- **WhatsApp**: (11) 98765-4321

## 📄 Licença

Este projeto foi desenvolvido especificamente para a EntreFerragens e contém funcionalidades personalizadas para o negócio.

## 🔄 Atualizações Futuras

Funcionalidades planejadas para próximas versões:
- Integração com gateway de pagamento
- Sistema de cupons de desconto
- Relatórios avançados de vendas
- Notificações push
- API REST para mobile app
- Sistema de frete automático

---


