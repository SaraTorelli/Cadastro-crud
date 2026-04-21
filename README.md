CRUD de Usuários — Dashboard
Sobre o Projeto
CRUD completo de usuários desenvolvido como SPA (Single Page Application) utilizando React no frontend e WordPress com ACF (Advanced Custom Fields) no backend via REST API.

O frontend funciona de forma standalone abrindo o arquivo index.html diretamente no navegador, com dados persistidos em localStorage. O backend é um plugin WordPress que registra um Custom Post Type, campos ACF e endpoints REST personalizados para as operações de Create, Read, Update e Delete.

Funcionalidades
Dashboard
Cards com estatísticas em tempo real (total de usuários, cadastros do mês, com avatar, sem avatar)
Lista dos 5 últimos cadastros com foto, nome, email e data
Animação de hover nos cards (elevação com sombra)
Cadastro de Usuário
Formulário com todos os campos centralizados
Nome Completo — mínimo 3 caracteres
Email — validação em tempo real (regex que exige formato padrão com @, domínio e TLD válidos)
Senha — mínimo 6 caracteres, com botão olhinho para mostrar/ocultar
Confirmar Senha — validação em tempo real que mostra "As senhas não são iguais" ou "As senhas conferem" conforme digita, também com olhinho
CPF — máscara automática (XXX.XXX.XXX-XX), bloqueio de caracteres não numéricos via teclado, validação real dos dois dígitos verificadores, rejeita CPFs com todos os dígitos iguais
Data de Nascimento — input type date com bloqueio de datas futuras (atributo max), validação de idade mínima de 1 ano
Upload de Avatar — preview circular com conversão para base64 via FileReader, animação de hover (scale + sombra)
Após cadastro com sucesso, redireciona automaticamente para a listagem
Listagem de Usuários
Tabela responsiva com colunas: Foto, Nome, Email, CPF, Nascimento, Ações
Busca em tempo real por nome, email ou CPF
Botão "Novo Cadastro" na barra de busca
Avatares com animação de hover (scale + borda verde + sombra)
Iniciais do nome exibidas quando não há avatar
Colunas CPF e Nascimento ocultas no mobile para não quebrar layout
Estado vazio com mensagem contextual (diferente para "sem usuários" vs "sem resultados na busca")
Edição de Usuário
Modal com formulário preenchido com os dados atuais
Reutiliza o mesmo componente de formulário do cadastro
Campo de senha opcional na edição (dica: "deixe vazio para manter")
Fecha clicando fora do modal ou no botão X
Toast de sucesso ao atualizar
Exclusão de Usuário
Modal de confirmação com aviso vermelho destacando o nome do usuário
Mensagem clara: "Esta ação não pode ser desfeita"
Botões "Cancelar" e "Sim, Excluir" com cores distintas
Toast de sucesso ao deletar
Navegação e Layout
Sidebar fixa com indicador lateral animado no item ativo
Header mobile com botão hamburger e overlay ao abrir menu
Transição de página com animação slideInPage
Toasts de notificação no canto superior direito (sucesso verde, erro vermelho)
Paleta de cores em verde esmeralda com fundo off-white (sem azul/roxo padrão)
Tipografia com Space Grotesk (títulos) + DM Sans (corpo)
Totalmente responsivo (desktop, tablet, mobile)
Respeita prefers-reduced-motion para acessibilidade
Como Rodar — SPA Standalone
É a forma mais simples. Não precisa de servidor, Docker ou WordPress.

Tecnologias Utilizadas
| Camada | Tecnologia |
|--------|-----------|
| Frontend | React 18 (via CDN) |
| Gerenciamento de Estado | Context API do React |
| Estilização | CSS puro com variáveis customizadas |
| Ícones | Font Awesome 6 |
| Tipografia | Space Grotesk + DM Sans (Google Fonts) |
| Backend | WordPress 6.4 |
| Campos Customizados | ACF (Advanced Custom Fields) |
| API | WordPress REST API com endpoints customizados |
| PHP | 7.4+ (versão do WordPress) |
| Containerização | Docker + Docker Compose |
| Servidor Web | Apache (WordPress) + Nginx (Frontend) |
| Banco de Dados | MySQL 8.0 |

Organização lógica dos componentes dentro do index.html:

AppProvider          → Estado global (usuários, página, toasts)
  ├── App            → Layout com sidebar + conteúdo
  │   ├── Sidebar    → Navegação lateral
  │   ├── MobileHeader → Header hamburger (mobile)
  │   ├── Dashboard  → Cards de estatísticas + últimos cadastros
  │   ├── Cadastro   → Formulário de novo usuário
  │   ├── Listagem   → Tabela com busca e ações
  │   └── Toast      → Notificações temporárias
  ├── EditarModal    → Modal de edição (reutiliza formulário)
  └── DeletarModal   → Modal de confirmação de exclusão

Componentes auxiliares:
  ├── CampoSenha     → Input de senha com olhinho
  ├── AvatarUpload   → Upload de imagem com preview
  └── (funções)     → mascaraCPF, validarCPF, validarEmail, validarDataNascimento
  


Abra o arquivo index.html diretamente no navegador (duplo clique ou arraste para aba)
O CRUD funciona imediatamente com 5 usuários de exemplo pré-carregados
Todos os dados ficam salvos no localStorage do navegador
Para limpar os dados, abra o DevTools > Application > Local Storage > delete crud_usuarios
Nota: Neste modo o backend é simulado no frontend. Para conectar com o WordPress real, veja a seção abaixo.

Como Rodar — Com WordPress + Docker
Estrutura de Pastas
projeto-crud/
├── index.html ← Frontend SPA
├── backend/
│ └── crud-wp-plugin.php ← Plugin WordPress
├── Dockerfile
├── docker-compose.yml
└── README.md


### Arquivo: `Dockerfile`

```dockerfile
FROM wordpress:6.4-apache

# Instala dependências necessárias para o PHP
RUN apt-get update && apt-get install -y \
    libpng-dev \
    libjpeg-dev \
    libzip-dev \
    unzip \
    && rm -rf /var/lib/apt/lists/*

# Habilita extensões PHP (gd para imagens, zip para uploads)
RUN docker-php-ext-configure gd --with-jpeg \
    && docker-php-ext-install gd zip

# Instala o WP-CLI para comandos WordPress via terminal
RUN curl -O https://raw.githubusercontent.com/wp-cli/builds/gh-pages/phar/wp-cli.phar \
    && chmod +x wp-cli.phar \
    && mv wp-cli.phar /usr/local/bin/wp

# Copia o plugin para o diretório de plugins do WordPress
COPY backend/crud-wp-plugin.php /var/www/html/wp-content/plugins/crud-usuarios/

# Configura permissões corretas para o Apache escrever
RUN chown -R www-data:www-data /var/www/html/wp-content/plugins/crud-usuarios

EXPOSE 80


Arquivo: docker-compose.yml

version: '3.8'

services:
  # Banco de dados MySQL
  db:
    image: mysql:8.0
    environment:
      MYSQL_ROOT_PASSWORD: root_secret
      MYSQL_DATABASE: wordpress_crud
      MYSQL_USER: wp_user
      MYSQL_PASSWORD: wp_password
    volumes:
      - db_data:/var/lib/mysql
    ports:
      - "3306:3306"
    networks:
      - crud_network

  # WordPress com Apache e PHP
  wordpress:
    build: .
    depends_on:
      - db
    environment:
      WORDPRESS_DB_HOST: db:3306
      WORDPRESS_DB_USER: wp_user
      WORDPRESS_DB_PASSWORD: wp_password
      WORDPRESS_DB_NAME: wordpress_crud
    ports:
      - "8080:80"
    volumes:
      - wp_data:/var/www/html
    networks:
      - crud_network

  # Nginx servindo o frontend SPA
  frontend:
    image: nginx:alpine
    ports:
      - "3000:80"
    volumes:
      - ./index.html:/usr/share/nginx/html/index.html:ro
    networks:
      - crud_network
    depends_on:
      - wordpress

volumes:
  db_data:
  wp_data:

networks:
  crud_network:
    driver: bridge

    Arquivo: backend/crud-wp-plugin.php

    <?php
/**
 * Plugin Name: CRUD de Usuários
 * Description: Plugin para gerenciar usuários via REST API com ACF
 * Version: 1.0.0
 * Author: Candidato
 * Text Domain: crud-usuarios
 */

// Previne acesso direto ao arquivo
if (!defined('ABSPATH')) {
    exit;
}

class CRUD_Usuarios_Plugin
{

    public function __construct()
    {
        add_action('init', array($this, 'registrar_post_type'));
        add_action('acf/init', array($this, 'registrar_campos_acf'));
        add_action('rest_api_init', array($this, 'registrar_endpoints_rest'));
    }

    /**
     * Registra o Custom Post Type "usuario"
     * show_in_rest = true para expor no endpoint padrão do WP
     * public = false para não aparecer no site público
     */
    public function registrar_post_type()
    {
        register_post_type('usuario', array(
            'labels' => array(
                'name'               => 'Usuários',
                'singular_name'      => 'Usuário',
                'add_new'            => 'Adicionar Novo',
                'add_new_item'       => 'Adicionar Novo Usuário',
                'edit_item'          => 'Editar Usuário',
                'view_item'          => 'Ver Usuário',
                'all_items'          => 'Todos os Usuários',
                'search_items'       => 'Buscar Usuários',
                'not_found'          => 'Nenhum usuário encontrado',
            ),
            'public'             => false,
            'show_ui'            => true,
            'show_in_menu'       => true,
            'show_in_rest'       => true,
            'rest_base'          => 'usuarios',
            'menu_icon'          => 'dashicons-groups',
            'supports'           => array('title'),
            'capability_type'    => 'post',
        ));
    }

    /**
     * Registra os campos ACF programaticamente
     * Todos os campos ficam visíveis no admin do WordPress
     * quando editar um usuário no painel
     */
    public function registrar_campos_acf()
    {
        if (!function_exists('acf_add_local_field_group')) {
            return;
        }

        acf_add_local_field_group(array(
            'key'      => 'grupo_campos_usuario',
            'title'    => 'Dados do Usuário',
            'fields'   => array(
                array(
                    'key'           => 'campo_email',
                    'label'         => 'Email',
                    'name'          => 'email',
                    'type'          => 'email',
                    'required'      => 1,
                    'instructions'  => 'Email do usuário',
                ),
                array(
                    'key'           => 'campo_senha',
                    'label'         => 'Senha',
                    'name'          => 'senha',
                    'type'          => 'password',
                    'required'      => 1,
                    'instructions'  => 'Senha do usuário (mínimo 6 caracteres)',
                ),
                array(
                    'key'           => 'campo_cpf',
                    'label'         => 'CPF',
                    'name'          => 'cpf',
                    'type'          => 'text',
                    'required'      => 1,
                    'instructions'  => 'CPF no formato 000.000.000-00',
                    'maxlength'     => 14,
                ),
                array(
                    'key'           => 'campo_data_nascimento',
                    'label'         => 'Data de Nascimento',
                    'name'          => 'data_nascimento',
                    'type'          => 'date_picker',
                    'required'      => 1,
                    'display_format' => 'd/m/Y',
                    'return_format'  => 'Y-m-d',
                ),
                array(
                    'key'           => 'campo_avatar',
                    'label'         => 'Foto de Perfil',
                    'name'          => 'avatar',
                    'type'          => 'image',
                    'required'      => 0,
                    'return_format' => 'url',
                    'instructions'  => 'Foto de perfil do usuário',
                ),
            ),
            'location' => array(
                array(
                    array(
                        'param'    => 'post_type',
                        'operator' => '==',
                        'value'    => 'usuario',
                    ),
                ),
            ),
        ));
    }

    /**
     * Registra os endpoints REST personalizados
     * Todos com permission_callback = __return_true
     * pois o desafio dispensa autenticação
     */
    public function registrar_endpoints_rest()
    {

        // GET /wp-json/crud/v1/usuarios — Listar todos
        register_rest_route('crud/v1', '/usuarios', array(
            'methods'             => 'GET',
            'callback'            => array($this, 'listar_usuarios'),
            'permission_callback' => '__return_true',
        ));

        // POST /wp-json/crud/v1/usuarios — Criar novo
        register_rest_route('crud/v1', '/usuarios', array(
            'methods'             => 'POST',
            'callback'            => array($this, 'criar_usuario'),
            'permission_callback' => '__return_true',
        ));

        // PUT /wp-json/crud/v1/usuarios/{id} — Atualizar
        register_rest_route('crud/v1', '/usuarios/(?P<id>\d+)', array(
            'methods'             => 'PUT',
            'callback'            => array($this, 'atualizar_usuario'),
            'permission_callback' => '__return_true',
        ));

        // DELETE /wp-json/crud/v1/usuarios/{id} — Deletar
        register_rest_route('crud/v1', '/usuarios/(?P<id>\d+)', array(
            'methods'             => 'DELETE',
            'callback'            => array($this, 'deletar_usuario'),
            'permission_callback' => '__return_true',
        ));
    }

    /**
     * Lista todos os usuários com os campos ACF
     * Retorna array com id, nome, email, cpf, dataNascimento, avatar, criadoEm
     */
    public function listar_usuarios($request)
    {
        $args = array(
            'post_type'      => 'usuario',
            'posts_per_page' => -1,
            'post_status'    => 'publish',
        );

        $query    = new WP_Query($args);
        $usuarios = array();

        foreach ($query->posts as $post) {
            $usuarios[] = array(
                'id'             => $post->ID,
                'nome'           => $post->post_title,
                'email'          => get_field('email', $post->ID),
                'cpf'            => get_field('cpf', $post->ID),
                'dataNascimento' => get_field('data_nascimento', $post->ID),
                'avatar'         => get_field('avatar', $post->ID),
                'criadoEm'       => get_the_date('d/m/Y', $post->ID),
            );
        }

        return rest_ensure_response($usuarios);
    }

    /**
     * Cria um novo usuário
     * Recebe JSON no body com nome, email, senha, cpf, dataNascimento, avatar
     * Retorna o ID criado e mensagem de sucesso (status 201)
     */
    public function criar_usuario($request)
    {
        $parametros = $request->get_json_params();

        // Validação do nome
        if (empty($parametros['nome'])) {
            return new WP_Error(
                'nome_vazio',
                'O campo nome é obrigatório',
                array('status' => 400)
            );
        }

        // Cria o post do tipo "usuario"
        $post_id = wp_insert_post(array(
            'post_title'  => sanitize_text_field($parametros['nome']),
            'post_type'   => 'usuario',
            'post_status' => 'publish',
        ));

        if (is_wp_error($post_id)) {
            return new WP_Error(
                'erro_criar',
                'Erro ao criar usuário',
                array('status' => 500)
            );
        }

        // Salva cada campo ACF se foi enviado
        if (!empty($parametros['email'])) {
            update_field('email', sanitize_email($parametros['email']), $post_id);
        }
        if (!empty($parametros['senha'])) {
            update_field('senha', $parametros['senha'], $post_id);
        }
        if (!empty($parametros['cpf'])) {
            update_field('cpf', sanitize_text_field($parametros['cpf']), $post_id);
        }
        if (!empty($parametros['dataNascimento'])) {
            update_field('data_nascimento', $parametros['dataNascimento'], $post_id);
        }
        if (!empty($parametros['avatar'])) {
            update_field('avatar', $parametros['avatar'], $post_id);
        }

        return rest_ensure_response(array(
            'id'       => $post_id,
            'mensagem' => 'Usuário criado com sucesso',
        ), 201);
    }

    /**
     * Atualiza um usuário existente pelo ID
     * Só atualiza os campos que forem enviados no JSON
     */
    public function atualizar_usuario($request)
    {
        $id         = $request['id'];
        $parametros = $request->get_json_params();

        // Verifica se o post existe e é do tipo certo
        $post = get_post($id);
        if (!$post || $post->post_type !== 'usuario') {
            return new WP_Error(
                'nao_encontrado',
                'Usuário não encontrado',
                array('status' => 404)
            );
        }

        // Atualiza o título se enviado
        if (!empty($parametros['nome'])) {
            wp_update_post(array(
                'ID'         => $id,
                'post_title' => sanitize_text_field($parametros['nome']),
            ));
        }

        // Atualiza os campos ACF enviados
        $mapa_campos = array(
            'email'          => 'email',
            'senha'          => 'senha',
            'cpf'            => 'cpf',
            'dataNascimento' => 'data_nascimento',
            'avatar'         => 'avatar',
        );

        foreach ($mapa_campos as $chave => $campo_acf) {
            if (isset($parametros[$chave]) && $parametros[$chave] !== '') {
                update_field(
                    $campo_acf,
                    sanitize_text_field($parametros[$chave]),
                    $id
                );
            }
        }

        return rest_ensure_response(array(
            'id'       => $id,
            'mensagem' => 'Usuário atualizado com sucesso',
        ));
    }

    /**
     * Deleta um usuário pelo ID
     * O segundo parâmetro true de wp_delete_post remove permanentemente (não vai pra lixeira)
     */
    public function deletar_usuario($request)
    {
        $id   = $request['id'];
        $post = get_post($id);

        if (!$post || $post->post_type !== 'usuario') {
            return new WP_Error(
                'nao_encontrado',
                'Usuário não encontrado',
                array('status' => 404)
            );
        }

        wp_delete_post($id, true);

        return rest_ensure_response(array(
            'id'       => $id,
            'mensagem' => 'Usuário deletado com sucesso',
        ));
    }
}

// Inicializa o plugin
new CRUD_Usuarios_Plugin();

Passo a Passo com Docker

# 1. Organize os arquivos na estrutura acima
# 2. Dentro da pasta do projeto, execute:
docker compose up --build

# 3. Acesse o WordPress para instalar:
#    http://localhost:8080
#    Siga a instalação padrão (escolha idioma, preencha dados do admin)

# 4. No painel do WordPress, instale e ative o plugin ACF:
#    Plugins > Adicionar Novo > Busque "Advanced Custom Fields" > Instalar > Ativar

# 5. Ative o plugin "CRUD de Usuários":
#    Plugins > CRUD de Usuários > Ativar

# 6. O frontend estará disponível em:
#    http://localhost:3000

# 7. Para parar os containers:
docker compose down

# 8. Para parar e remover volumes (limpa tudo):
docker compose down -v

Endpoints REST Disponíveis
Depois do WordPress configurado com o plugin ativo, estes endpoints ficam disponíveis:

| Método | URL | Descrição |
|--------|-----|-----------|
| `GET` | `/wp-json/crud/v1/usuarios` | Lista todos os usuários |
| `POST` | `/wp-json/crud/v1/usuarios` | Cria um novo usuário |
| `PUT` | `/wp-json/crud/v1/usuarios/{id}` | Atualiza um usuário |
| `DELETE` | `/wp-json/crud/v1/usuarios/{id}` | Deleta um usuário |


Exemplo de requisição POST (criar usuário)

curl -X POST http://localhost:8080/wp-json/crud/v1/usuarios \
  -H "Content-Type: application/json" \
  -d '{
    "nome": "Maria Silva",
    "email": "maria.silva@gmail.com",
    "senha": "123456",
    "cpf": "111.222.333-44",
    "dataNascimento": "1990-05-20",
    "avatar": ""
  }'

  Exemplo de requisição GET (listar todos)
  curl http://localhost:8080/wp-json/crud/v1/usuarios

  Exemplo de requisição PUT (atualizar)
  curl -X PUT http://localhost:8080/wp-json/crud/v1/usuarios/12 \
  -H "Content-Type: application/json" \
  -d '{
    "nome": "Maria Silva Santos",
    "email": "maria.santos@gmail.com"
  }'

  Exemplo de requisição DELETE (deletar)
  curl -X DELETE http://localhost:8080/wp-json/crud/v1/usuarios/12

  Como Conectar o Frontend ao WordPress 
O index.html atual funciona com localStorage. Para conectar com a API do WordPress, basta alterar as funções no AppProvider do React para usar fetch()
// Substituir a função cadastrarUsuario no AppProvider
async function cadastrarUsuario(dados) {
    const resposta = await fetch('http://localhost:8080/wp-json/crud/v1/usuarios', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(dados)
    });
    const resultado = await resposta.json();
    if (resposta.ok) {
        mostrarToast('Usuário cadastrado com sucesso!', 'success');
        setPagina('listagem');
        // Recarrega a lista do backend
        carregarUsuarios();
    } else {
        mostrarToast('Erro ao cadastrar: ' + resultado.message, 'danger');
    }
}

// Substituir o useState de usuários por função que busca da API
async function carregarUsuarios() {
    const resposta = await fetch('http://localhost:8080/wp-json/crud/v1/usuarios');
    const dados = await resposta.json();
    setUsuarios(dados);
}

// No useEffect inicial, ao invés de ler localStorage:
useEffect(() => {
    carregarUsuarios();
}, []);

