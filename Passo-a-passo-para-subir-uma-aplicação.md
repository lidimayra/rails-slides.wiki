## 1. Renderização de view

Iniciar rails app e mover para o diretório criado:

```
$ rails new rails-app && cd rails-app
```

Subir o servidor Rails:
```
$ rails server
```

Abrir o navegador e acessar http://localhost:3000/
Temos um servidor rodando. Este é um servidor interno.

Gerar um controller:
```
$ rails generate controller posts
```

Agora, ao acessar no navegador o endereço http://localhost:3000/posts, é possível perceber uma tela de erro indicando que não há uma rota definida para este caminho.

Abrir o arquivo `config/routes.yml` e inserir a rota:
```ruby
resources :posts
```

Ao acessar no navegador o endereço http://localhost:3000/posts, ainda há um erro, porém diferente do anterior. A mensagem indica que não há uma ação _index_ definida.

Abrir o controller e adicionar a ação _index_:
```ruby
def index
  render plain: "Hello"
end
```

Acessar no navegador o endereço http://localhost:3000/posts. A string digitada é exibida na tela.

Remover a action index do controller e criação de um `index.html` dentro da pasta `app/views/posts/`
```html
<h1>
    <center>Olá</center>
</h1>
```

---

## 2. Trabalhando com Models

Gerar um post utilizando o scaffold:
```
$ rails generate scaffold post titulo:string descricao:text lancamento:date
```

Como os arquivos de renderização com o mesmo nome já foram criados no passo anterior, é exibida uma pergunta se os arquivos devem ser sobrescritos. Confirmar.

Ao acessar no navegador o endereço http://localhost:3000/posts, há um erro informando as migrações pendentes.

Para rodar as migrações:
```
$ rake db:migrate
```

Acessar http://localhost:3000/posts.
É possível criar, listar, visualizar, editar e remover os elementos criados utilizando a interface disponível.