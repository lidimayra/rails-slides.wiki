Criar rails app:
$ rails new rails-app

Mover para a pasta criada:
$ cd rails-app

Subir o servidor Rails:
$ rails server

Verificar o servidor funcionando. O único prerequisito é possuir o Ruby on Rails instalado.

Abrir o navegador e acessar:
http://localhost:3000/

Temos um servidor rodando. Este é um servidor interno.

Listar os arquivos criados automaticamente pelo Rails.

Gerar controller:
$ rails generate controller posts

Acesso navegador: http://localhost:3000/posts
e mostro a tela de erro indicando que não há rota.

Abro config/routes e insiro a rota
resources :posts

Acesso navegador: http://localhost:3000/posts
E mostro a tela de erro indicando que não há ação index.

Abro o controller e adiciono a action index:
def index
  render plain: "Hello"
end

Acesso navegador: http://localhost:3000/posts
E mostro a tela contendo a string digitada.

Removo a action index e crio um index.html
<h1><center>Olá</center></h1>

Atenção para o conceito de convenção sobre configuração.
Percebam que para renderizar uma string em uma tela, eu não necessitei configurar o caminho inteiro passo-a-passo.
Ao definir uma action denominada index, é convencionado que suas instruções seja disponibilizadas na listagem dos recursos (nesse caso os posts)
E mesmo sem ter a action index, se eu tenho um index.html, o seu conteúdo é exibido diretamente.

-------------------------------

Trabalhando com Models
$ rails generate scaffold post titulo:string descricao:text lancamento:date

Pergunta se eu quero sobrescrever. Confirmo.
Abro o navegador e mostro a tela de erro e exibo o erro de migrações pendentes.

Rodo as migrações:
rake db:migrate

Acesso navegador: http://localhost:3000/posts
Exibo a criação, listagem, visualização, edição e remoção de elementos.

Toda a interface foi criada pela magia do scaffold.

--------

Posso abrir qualquer arquivo (como posts/index.html.erb) e customizá-lo da forma que for melhor.

--------

Validações:
Salvo um post com titulo em branco.

Inclusão de validação:
Abro o model post e adiciono:
validates :titulo, presence: true

Tento salvar um post sem título e exibo o erro

-----------

log
visualizar o SQL sendo executado

-----------

rails console