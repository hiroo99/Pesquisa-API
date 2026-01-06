# Pesquisa: Implementações de Tecnologias de Comunicação em Python

## 1. REST (Representational State Transfer)

### O que é?

REST é um estilo arquitetural para criar APIs web. Usa métodos HTTP padrão (GET, POST, PUT, DELETE) para realizar operações em recursos identificados por URLs. É simples, escalável e a abordagem mais comum na web moderna.

### Como funciona?

- Cliente faz uma requisição HTTP a um endpoint (URL)
- Servidor processa a requisição
- Servidor retorna uma resposta com dados (geralmente JSON) e código de status HTTP
- Cliente usa os dados retornados

### Exemplo Prático - Servidor REST com Flask

```python
from flask import Flask, jsonify, request

app = Flask(__name__)

# Simulando um banco de dados em memória
usuarios = [
    {'id': 1, 'nome': 'João', 'email': 'joao@email.com'},
    {'id': 2, 'nome': 'Maria', 'email': 'maria@email.com'}
]

# GET - Buscar todos os usuários
@app.route('/api/usuarios', methods=['GET'])
def listar_usuarios():
    return jsonify(usuarios), 200

# GET - Buscar usuário por ID
@app.route('/api/usuarios/<int:user_id>', methods=['GET'])
def obter_usuario(user_id):
    usuario = next((u for u in usuarios if u['id'] == user_id), None)
    if usuario:
        return jsonify(usuario), 200
    return jsonify({'erro': 'Usuário não encontrado'}), 404

# POST - Criar novo usuário
@app.route('/api/usuarios', methods=['POST'])
def criar_usuario():
    dados = request.get_json()
    novo_id = max([u['id'] for u in usuarios]) + 1
    novo_usuario = {'id': novo_id, 'nome': dados['nome'], 'email': dados['email']}
    usuarios.append(novo_usuario)
    return jsonify(novo_usuario), 201

# PUT - Atualizar usuário
@app.route('/api/usuarios/<int:user_id>', methods=['PUT'])
def atualizar_usuario(user_id):
    usuario = next((u for u in usuarios if u['id'] == user_id), None)
    if not usuario:
        return jsonify({'erro': 'Usuário não encontrado'}), 404
    dados = request.get_json()
    usuario.update(dados)
    return jsonify(usuario), 200

# DELETE - Deletar usuário
@app.route('/api/usuarios/<int:user_id>', methods=['DELETE'])
def deletar_usuario(user_id):
    global usuarios
    usuarios = [u for u in usuarios if u['id'] != user_id]
    return '', 204

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

### Exemplo Prático - Cliente REST com Requests

```python
import requests

BASE_URL = 'http://localhost:5000/api'

# GET - Listar todos
response = requests.get(f'{BASE_URL}/usuarios')
print('Listar:', response.json())

# GET - Um específico
response = requests.get(f'{BASE_URL}/usuarios/1')
print('Um usuário:', response.json())

# POST - Criar
novo = {'nome': 'Pedro', 'email': 'pedro@email.com'}
response = requests.post(f'{BASE_URL}/usuarios', json=novo)
print('Criado:', response.json())

# PUT - Atualizar
atualizado = {'nome': 'João Silva'}
response = requests.put(f'{BASE_URL}/usuarios/1', json=atualizado)
print('Atualizado:', response.json())

# DELETE - Remover
response = requests.delete(f'{BASE_URL}/usuarios/1')
print('Status DELETE:', response.status_code)
```

### Conceitos Principais

- **Métodos HTTP**: GET (ler), POST (criar), PUT (atualizar), DELETE (remover)
- **Códigos de Status**: 200 (OK), 201 (criado), 400 (erro), 404 (não encontrado), 500 (erro servidor)
- **Stateless**: Cada requisição é independente, sem memória de estado anterior
- **Recursos**: Dados identificados por URLs únicas

### Casos de Uso Comuns

- APIs públicas e privadas de serviços web
- Aplicações mobile comunicando com backend
- Integrações entre sistemas
- Microsserviços

---

## 2. SOAP (Simple Object Access Protocol)

### O que é?

SOAP é um protocolo baseado em XML para troca de mensagens estruturadas. É mais formal e complexo que REST, usado principalmente em ambientes corporativos legados. Todas as requisições são POST e a lógica está definida em um arquivo WSDL.

### Como funciona?

- Cliente cria uma mensagem XML seguindo a estrutura SOAP
- Envia para o servidor via HTTP POST
- Servidor processa e retorna uma resposta XML também em formato SOAP
- Cliente faz parsing da resposta XML

### Exemplo Prático - Servidor SOAP com Zeep

```python
from zeep import xsd
from zeep.wsdl import wsdl
from flask import Flask, request, make_response
from lxml import etree

# Simulando um servidor SOAP simples
# Nota: Para produção, use bibliotecas como 'spyne'

from spyne import Application, rpc, ServiceBase, Unicode, Integer
from spyne.protocol.soap import Soap11
from spyne.server.wsgi import WsgiApplication

# Definir tipos de dados
class Pessoa(ServiceBase):
    pass

# Definir serviço
class PessoaService(ServiceBase):
    pessoas = {
        1: {'id': 1, 'nome': 'João', 'idade': 30},
        2: {'id': 2, 'nome': 'Maria', 'idade': 25}
    }
    
    @rpc(Integer, _returns=Unicode)
    def obter_pessoa(ctx, pessoa_id):
        pessoa = PessoaService.pessoas.get(pessoa_id)
        if pessoa:
            return f"Nome: {pessoa['nome']}, Idade: {pessoa['idade']}"
        return "Pessoa não encontrada"
    
    @rpc(Unicode, Integer, _returns=Unicode)
    def criar_pessoa(ctx, nome, idade):
        novo_id = max(PessoaService.pessoas.keys()) + 1
        PessoaService.pessoas[novo_id] = {'id': novo_id, 'nome': nome, 'idade': idade}
        return f"Pessoa criada com ID: {novo_id}"

# Configurar aplicação SOAP
application = Application(
    [PessoaService],
    tns='pessoas.service',
    in_protocol=Soap11(validator='lxml'),
    out_protocol=Soap11()
)

# WSGI application
wsgi_app = WsgiApplication(application)

if __name__ == '__main__':
    import logging
    from wsgiref.simple_server import make_server
    
    logging.basicConfig(level=logging.DEBUG)
    logging.getLogger('spyne.protocol.xml').setLevel(logging.DEBUG)
    
    server = make_server('127.0.0.1', 8000, wsgi_app)
    print("Servidor SOAP rodando em http://127.0.0.1:8000")
    server.serve_forever()
```

### Exemplo Prático - Cliente SOAP com Zeep

```python
from zeep import Client

# Conectar ao WSDL
wsdl = 'http://localhost:8000/?wsdl'
client = Client(wsdl=wsdl)

# Chamar operação - Obter Pessoa
resultado = client.service.obter_pessoa(pessoa_id=1)
print('Resultado obter_pessoa:', resultado)

# Chamar operação - Criar Pessoa
resultado = client.service.criar_pessoa(nome='Pedro', idade=35)
print('Resultado criar_pessoa:', resultado)

# Visualizar WSDL
print(client.wsdl)
```

### Conceitos Principais

- **WSDL**: Arquivo XML descrevendo o serviço, operações e tipos de dados
- **Envelopes SOAP**: Estrutura XML padronizada com header e body
- **Faults**: Mecanismo de tratamento de erros em SOAP
- **Fortemente tipado**: Define tipos de dados explicitamente

### Casos de Uso Comuns

- Sistemas legados corporativos
- Integrações B2B
- Serviços financeiros e governamentais
- Quando é necessária segurança e confiabilidade garantidas

---

## 3. GraphQL

### O que é?

GraphQL é uma linguagem de query para APIs. Em vez de endpoints fixos retornando estruturas pré-definidas, o cliente especifica exatamente quais dados precisa. Um único endpoint processa queries complexas e retorna JSON.

### Como funciona?

- Cliente envia uma query GraphQL especificando campos desejados
- Servidor recebe a query, valida contra o schema definido
- Servidor executa resolvers para buscar os dados necessários
- Retorna JSON com apenas os campos solicitados

### Exemplo Prático - Servidor GraphQL com Ariadne

```python
from ariadne import QueryType, make_executable_schema, graphql_sync
from ariadne.asgi import GraphQL
from flask import Flask, request, jsonify

app = Flask(__name__)

# Definir o schema GraphQL
type_defs = """
    type Pessoa {
        id: Int!
        nome: String!
        email: String!
        idade: Int
    }
    
    type Post {
        id: Int!
        titulo: String!
        conteudo: String!
        autorId: Int!
    }
    
    type Query {
        pessoa(id: Int!): Pessoa
        pessoas: [Pessoa!]!
        posts: [Post!]!
        postsPorAutor(autorId: Int!): [Post!]!
    }
    
    type Mutation {
        criarPessoa(nome: String!, email: String!, idade: Int): Pessoa!
        atualizarPessoa(id: Int!, nome: String, email: String): Pessoa
    }
"""

# Dados simulados
pessoas_db = [
    {'id': 1, 'nome': 'João', 'email': 'joao@email.com', 'idade': 30},
    {'id': 2, 'nome': 'Maria', 'email': 'maria@email.com', 'idade': 25}
]

posts_db = [
    {'id': 1, 'titulo': 'Python Tips', 'conteudo': 'Dicas de Python', 'autorId': 1},
    {'id': 2, 'titulo': 'GraphQL', 'conteudo': 'Introdução ao GraphQL', 'autorId': 2}
]

# Resolvers para Query
query = QueryType()

@query.field("pessoa")
def resolve_pessoa(_, info, id):
    return next((p for p in pessoas_db if p['id'] == id), None)

@query.field("pessoas")
def resolve_pessoas(_, info):
    return pessoas_db

@query.field("posts")
def resolve_posts(_, info):
    return posts_db

@query.field("postsPorAutor")
def resolve_posts_por_autor(_, info, autorId):
    return [p for p in posts_db if p['autorId'] == autorId]

# Resolvers para Mutation
mutation = QueryType()

@mutation.field("criarPessoa")
def resolve_criar_pessoa(_, info, nome, email, idade=None):
    novo_id = max([p['id'] for p in pessoas_db]) + 1
    nova_pessoa = {'id': novo_id, 'nome': nome, 'email': email, 'idade': idade}
    pessoas_db.append(nova_pessoa)
    return nova_pessoa

@mutation.field("atualizarPessoa")
def resolve_atualizar_pessoa(_, info, id, nome=None, email=None):
    pessoa = next((p for p in pessoas_db if p['id'] == id), None)
    if pessoa:
        if nome:
            pessoa['nome'] = nome
        if email:
            pessoa['email'] = email
    return pessoa

# Criar schema
schema = make_executable_schema(type_defs, query, mutation)

# Endpoint GraphQL
@app.route('/graphql', methods=['POST'])
def graphql():
    data = request.get_json()
    success, result = graphql_sync(schema, data)
    return jsonify(result), 200 if success else 400

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

### Exemplo Prático - Cliente GraphQL com Requests

```python
import requests
import json

GRAPHQL_URL = 'http://localhost:5000/graphql'

# Query - Obter uma pessoa e seus posts
query = """
    query {
        pessoa(id: 1) {
            id
            nome
            email
        }
        postsPorAutor(autorId: 1) {
            titulo
            conteudo
        }
    }
"""

response = requests.post(GRAPHQL_URL, json={'query': query})
print('Query Response:', json.dumps(response.json(), indent=2))

# Mutation - Criar pessoa
mutation = """
    mutation {
        criarPessoa(nome: "Pedro", email: "pedro@email.com", idade: 35) {
            id
            nome
            email
        }
    }
"""

response = requests.post(GRAPHQL_URL, json={'query': mutation})
print('Mutation Response:', json.dumps(response.json(), indent=2))

# Query com apenas campos específicos
query_otimizado = """
    query {
        pessoas {
            id
            nome
        }
    }
"""

response = requests.post(GRAPHQL_URL, json={'query': query_otimizado})
print('Otimizado:', json.dumps(response.json(), indent=2))
```

### Conceitos Principais

- **Schema**: Define tipos, queries, mutations e suas estruturas
- **Resolvers**: Funções que retornam dados para cada campo
- **Queries**: Solicitações de leitura de dados
- **Mutations**: Solicitações para modificar dados
- **Over/Under-fetching**: GraphQL resolve problema de obter dados desnecessários

### Casos de Uso Comuns

- Aplicações mobile com requisitos de banda limitada
- APIs complexas com múltiplas entidades relacionadas
- Quando o cliente precisa de controle fino sobre dados retornados
- Dashboards com diferentes necessidades de dados

---

## 4. Webhook

### O que é?

Webhook é um mecanismo de "callback" onde um serviço envia dados a outro quando um evento ocorre. Em vez do cliente fazer polling (verificar constantemente), o servidor notifica o cliente quando algo acontece.

### Como funciona?

- Cliente registra uma URL (webhook) no servidor
- Servidor detecta um evento
- Servidor faz POST para a URL registrada com dados do evento
- Cliente recebe e processa a notificação

### Exemplo Prático - Servidor com Webhooks

```python
from flask import Flask, request, jsonify
from datetime import datetime
import requests

app = Flask(__name__)

# Simulando um banco de dados
pedidos = {}
webhooks_registrados = []

# Endpoint para registrar webhooks
@app.route('/api/webhooks/registrar', methods=['POST'])
def registrar_webhook():
    dados = request.get_json()
    url = dados.get('url')
    evento = dados.get('evento')  # 'pedido_criado', 'pedido_finalizado'
    
    if not url or not evento:
        return jsonify({'erro': 'URL e evento são obrigatórios'}), 400
    
    webhook = {'url': url, 'evento': evento, 'criado_em': datetime.now().isoformat()}
    webhooks_registrados.append(webhook)
    
    return jsonify(webhook), 201

# Função para disparar webhooks
def dispararar_webhooks(evento, dados_evento):
    for webhook in webhooks_registrados:
        if webhook['evento'] == evento:
            try:
                payload = {
                    'evento': evento,
                    'timestamp': datetime.now().isoformat(),
                    'dados': dados_evento
                }
                requests.post(webhook['url'], json=payload, timeout=5)
                print(f"Webhook enviado para {webhook['url']}")
            except Exception as e:
                print(f"Erro ao enviar webhook: {e}")

# Endpoint para criar pedido
@app.route('/api/pedidos', methods=['POST'])
def criar_pedido():
    dados = request.get_json()
    pedido_id = len(pedidos) + 1
    
    novo_pedido = {
        'id': pedido_id,
        'cliente': dados.get('cliente'),
        'total': dados.get('total'),
        'status': 'pendente',
        'criado_em': datetime.now().isoformat()
    }
    
    pedidos[pedido_id] = novo_pedido
    
    # Disparar webhook
    dispararar_webhooks('pedido_criado', novo_pedido)
    
    return jsonify(novo_pedido), 201

# Endpoint para atualizar status do pedido
@app.route('/api/pedidos/<int:pedido_id>/finalizar', methods=['PUT'])
def finalizar_pedido(pedido_id):
    if pedido_id not in pedidos:
        return jsonify({'erro': 'Pedido não encontrado'}), 404
    
    pedidos[pedido_id]['status'] = 'finalizado'
    pedidos[pedido_id]['finalizado_em'] = datetime.now().isoformat()
    
    # Disparar webhook
    dispararar_webhooks('pedido_finalizado', pedidos[pedido_id])
    
    return jsonify(pedidos[pedido_id]), 200

# Endpoint para listar webhooks
@app.route('/api/webhooks', methods=['GET'])
def listar_webhooks():
    return jsonify(webhooks_registrados), 200

if __name__ == '__main__':
    app.run(debug=True, port=5000)
```

### Exemplo Prático - Cliente Webhook (Receptor)

```python
from flask import Flask, request, jsonify
from datetime import datetime

app = Flask(__name__)

# Endpoint que receberá os webhooks
@app.route('/webhooks/eventos', methods=['POST'])
def receber_webhook():
    dados = request.get_json()
    
    evento = dados.get('evento')
    timestamp = dados.get('timestamp')
    dados_evento = dados.get('dados')
    
    print(f"[{timestamp}] Evento recebido: {evento}")
    print(f"Dados: {dados_evento}")
    
    # Processar evento
    if evento == 'pedido_criado':
        print(f"✓ Novo pedido: {dados_evento['cliente']}")
        # Lógica: enviar email, atualizar inventário, etc.
    
    elif evento == 'pedido_finalizado':
        print(f"✓ Pedido finalizado: ID {dados_evento['id']}")
        # Lógica: gerar relatório, enviar nota fiscal, etc.
    
    # Retornar sucesso
    return jsonify({'status': 'recebido'}), 200

if __name__ == '__main__':
    app.run(debug=True, port=5001)
```

### Exemplo Prático - Registrando e Testando Webhooks

```python
import requests
import threading
from time import sleep

# 1. Iniciar servidor receptor (em outra aba/terminal)
# python cliente_webhook.py

# 2. Registrar webhook
webhook_url = 'http://localhost:5001/webhooks/eventos'
resposta = requests.post(
    'http://localhost:5000/api/webhooks/registrar',
    json={'url': webhook_url, 'evento': 'pedido_criado'}
)
print('Webhook registrado:', resposta.json())

# 3. Criar um pedido (isso vai disparar o webhook)
novo_pedido = {
    'cliente': 'João Silva',
    'total': 150.00
}
resposta = requests.post('http://localhost:5000/api/pedidos', json=novo_pedido)
print('Pedido criado:', resposta.json())

# O servidor receptor receberá a notificação automaticamente!
```

### Conceitos Principais

- **Event-driven**: Sistema baseado em eventos, não em polling
- **Assíncrono**: Cliente não espera resposta (fire-and-forget)
- **Notificação em tempo real**: Receptor é notificado imediatamente
- **Retry logic**: Geralmente há tentativas de reenvio se falhar

### Casos de Uso Comuns

- Notificações de pagamento (Stripe, PayPal)
- Atualizações de status de pedidos
- Integrações em tempo real
- Sistemas de alertas e monitoramento
- CI/CD pipelines

---

## 5. WebSocket

### O que é?

WebSocket estabelece uma conexão persistente (full-duplex) entre cliente e servidor. Depois da conexão inicial, ambos podem enviar mensagens a qualquer momento sem estabelecer novas conexões HTTP.

### Como funciona?

- Cliente faz handshake WebSocket com o servidor
- Conexão TCP permanece aberta
- Cliente e servidor trocam mensagens em tempo real
- Conexão pode ser fechada por qualquer um

### Exemplo Prático - Servidor WebSocket com Flask-SocketIO

```python
from flask import Flask, render_template_string
from flask_socketio import SocketIO, emit, join_room, leave_room
from datetime import datetime

app = Flask(__name__)
app.config['SECRET_KEY'] = 'chave-secreta'
socketio = SocketIO(app, cors_allowed_origins="*")

# Armazenar usuários conectados
usuarios_conectados = {}
salas = {}  # Salas de chat

# HTML para visualizar (opcional)
html = """
<!DOCTYPE html>
<html>
<head>
    <title>WebSocket Chat</title>
    <script src="https://cdn.socket.io/4.5.4/socket.io.min.js"></script>
</head>
<body>
    <h1>Chat em Tempo Real</h1>
    <input id="username" placeholder="Seu nome" />
    <button onclick="conectar()">Conectar</button>
    <hr>
    <div id="messages" style="border:1px solid; height:300px; overflow:auto;"></div>
    <input id="message" placeholder="Mensagem" />
    <button onclick="enviarMensagem()">Enviar</button>
    
    <script>
        const socket = io();
        let username = '';
        
        function conectar() {
            username = document.getElementById('username').value;
            socket.emit('conectar', {nome: username});
        }
        
        function enviarMensagem() {
            const msg = document.getElementById('message').value;
            socket.emit('mensagem', {texto: msg, nome: username});
            document.getElementById('message').value = '';
        }
        
        socket.on('usuario_conectado', (dados) => {
            const div = document.getElementById('messages');
            div.innerHTML += `<p><strong>${dados.nome}</strong> conectou</p>`;
            div.scrollTop = div.scrollHeight;
        });
        
        socket.on('nova_mensagem', (dados) => {
            const div = document.getElementById('messages');
            div.innerHTML += `<p><strong>${dados.nome}:</strong> ${dados.texto}</p>`;
            div.scrollTop = div.scrollHeight;
        });
    </script>
</body>
</html>
"""

@app.route('/')
def index():
    return render_template_string(html)

# Evento: usuário conecta
@socketio.on('conectar')
def handle_connect(dados):
    username = dados.get('nome', 'Anônimo')
    usuarios_conectados[request.sid] = username
    
    print(f"✓ {username} conectado")
    
    # Notificar todos
    emit('usuario_conectado', {
        'nome': username,
        'timestamp': datetime.now().isoformat(),
        'total_conectados': len(usuarios_conectados)
    }, broadcast=True)

# Evento: receber mensagem
@socketio.on('mensagem')
def handle_mensagem(dados):
    print(f"Mensagem de {dados['nome']}: {dados['texto']}")
    
    # Repassar para todos
    emit('nova_mensagem', {
        'nome': dados['nome'],
        'texto': dados['texto'],
        'timestamp': datetime.now().isoformat()
    }, broadcast=True)

# Evento: usuário desconecta
@socketio.on('disconnect')
def handle_disconnect():
    username = usuarios_conectados.pop(request.sid, 'Desconhecido')
    print(f"✗ {username} desconectado")
    
    emit('usuario_desconectado', {
        'nome': username,
        'timestamp': datetime.now().isoformat(),
        'total_conectados': len(usuarios_conectados)
    }, broadcast=True)

if __name__ == '__main__':
    socketio.run(app, debug=True, host='localhost', port=5000)
```

### Exemplo Prático - Cliente WebSocket com Python

```python
import socketio
import time

# Criar cliente
sio = socketio.Client()

@sio.event
def connect():
    print('Conectado ao servidor!')
    sio.emit('conectar', {'nome': 'Cliente Python'})

@sio.event
def usuario_conectado(dados):
    print(f"→ {dados['nome']} conectou ({dados['total_conectados']} online)")

@sio.event
def nova_mensagem(dados):
    print(f"{dados['nome']}: {dados['texto']}")

@sio.event
def disconnect():
    print('Desconectado do servidor')

# Conectar
sio.connect('http://localhost:5000')

# Enviar algumas mensagens
time.sleep(1)
sio.emit('mensagem', {'texto': 'Olá pessoal!', 'nome': 'Cliente Python'})
time.sleep(1)
sio.emit('mensagem', {'texto': 'Tudo bem?', 'nome': 'Cliente Python'})

# Manter conectado
sio.wait()
```

### Exemplo Prático - WebSocket Puro com websockets

```python
import asyncio
import websockets
import json
from datetime import datetime

# Servidor WebSocket puro
async def manipular_cliente(websocket, path):
    nome_cliente = None
    
    try:
        async for mensagem in websocket:
            dados = json.loads(mensagem)
            
            if dados['tipo'] == 'conectar':
                nome_cliente = dados['nome']
                print(f"✓ {nome_cliente} conectou")
                
                resposta = {
                    'tipo': 'confirmacao',
                    'mensagem': f'Bem-vindo {nome_cliente}!',
                    'timestamp': datetime.now().isoformat()
                }
                await websocket.send(json.dumps(resposta))
            
            elif dados['tipo'] == 'mensagem':
                print(f"{nome_cliente}: {dados['texto']}")
                resposta = {
                    'tipo': 'echo',
                    'nome': nome_cliente,
                    'texto': dados['texto'],
                    'timestamp': datetime.now().isoformat()
                }
                await websocket.send(json.dumps(resposta))
    
    except websockets.exceptions.ConnectionClosed:
        print(f"✗ {nome_cliente} desconectou")

# Iniciar servidor
async def main():
    async with websockets.serve(manipular_cliente, "localhost", 8765):
        print("Servidor WebSocket rodando em ws://localhost:8765")
        await asyncio.Future()  # Rodar para sempre

if __name__ == "__main__":
    asyncio.run(main())
```

### Cliente WebSocket Puro

```python
import asyncio
import websockets
import json

async def cliente():
    uri = "ws://localhost:8765"
    
    async with websockets.connect(uri) as websocket:
        # Conectar
        await websocket.send(json.dumps({
            'tipo': 'conectar',
            'nome': 'Cliente WebSocket'
        }))
        
        resposta = await websocket.recv()
        print(f"Resposta: {resposta}")
        
        # Enviar mensagens
        for i in range(3):
            mensagem = {
                'tipo': 'mensagem',
                'texto': f'Mensagem {i+1}'
            }
            await websocket.send(json.dumps(mensagem))
            
            resposta = await websocket.recv()
            print(f"Echo recebido: {resposta}")
            
            await asyncio.sleep(1)

if __name__ == "__main__":
    asyncio.run(cliente())
```

### Conceitos Principais

- **Conexão persistente**: TCP mantém-se aberto
- **Full-duplex**: Cliente e servidor enviam simultaneamente
- **Baixa latência**: Não precisa de novos handshakes
- **Bidireccional**: Ambos iniciam comunicação
- **Escalabilidade**: Usa menos recursos que polling

### Casos de Uso Comuns

- Chat em tempo real
- Notificações em tempo real
- Jogos multiplayer
- Dashboards com dados atualizando em tempo real
- Streaming de dados (preço de ações, sensores IoT)
- Colaboração em tempo real (editores compartilhados)

---

## Comparação Resumida

| Aspecto | REST | SOAP | GraphQL | Webhook | WebSocket |
|---------|------|------|---------|---------|-----------|
| **Tipo** | Arquitetura | Protocolo | Query language | Callback | Protocolo |
| **Conexão** | Stateless HTTP | Stateless HTTP | Stateless HTTP | Stateless HTTP | Persistente |
| **Latência** | Média | Alta | Baixa | Variável | Muito baixa |
| **Simplicidade** | Alta | Baixa | Média | Média | Média |
| **Overhead** | Baixo | Alto (XML) | Baixo | Mínimo | Baixo |
| **Tempo real** | Não | Não | Não | Sim | Sim |
| **Uso Corporativo** | Comum | Legado | Crescente | Crescente | Crescente |
| **Curva de aprendizado** | Fácil | Difícil | Média | Fácil | Fácil |

---

## Conclusão

Cada tecnologia tem seu propósito:

- **REST**: Escolha padrão para APIs simples e CRUD, fácil de aprender e implementar
- **SOAP**: Para sistemas legados e requisitos rigorosos onde formalidade é importante
- **GraphQL**: Quando flexibilidade de dados é crítica e você quer evitar over/under-fetching
- **Webhook**: Para notificações assíncronas e sistemas baseados em eventos
- **WebSocket**: Quando precisa comunicação bidirecional em tempo real com baixa latência

### Quando usar cada uma?

**Use REST quando:**
- Você está construindo uma API simples com operações CRUD
- Precisa de algo padronizado e amplamente conhecido
- Sua aplicação não tem requisitos de tempo real críticos
- Quer máxima compatibilidade com ferramentas e navegadores

**Use SOAP quando:**
- Trabalha com sistemas corporativos legados
- Precisa de contratos rigorosamente definidos (WSDL)
- A segurança e confiabilidade são absolutas prioridades
- Você está em um ambiente governamental ou financeiro

**Use GraphQL quando:**
- Sua API é complexa com múltiplas entidades relacionadas
- Clientes têm requisitos variados de dados
- Quer reduzir tráfego de rede (importante para mobile)
- Precisa de documentação automática e ferramentas como Apollo
- Seus clientes querem máximo controle sobre dados retornados

**Use Webhook quando:**
- Quer notificar sistemas sobre eventos que aconteceram
- Prefere model push (servidor notifica) ao invés de pull (cliente pergunta)
- Integra com serviços de pagamento, CI/CD ou monitoramento
- Quer desacoplar sistemas de forma assíncrona

**Use WebSocket quando:**
- Precisa de comunicação bidirecional em tempo real
- Está desenvolvendo chat, jogos multiplayer ou dashboards ao vivo
- Quer minimizar latência
- Precisa de múltiplas mensagens rápidas entre cliente e servidor
- Está desenvolvendo colaboração em tempo real

### Combinando tecnologias

Muitos sistemas modernos usam várias delas juntas:

- **REST + Webhook**: API REST tradicional com notificações por webhook para eventos
- **GraphQL + WebSocket**: GraphQL para queries e subscriptions com WebSocket para atualizações em tempo real
- **REST + WebSocket**: REST para operações CRUD, WebSocket para notificações em tempo real
- **Webhook + GraphQL**: Webhooks enviando payloads que descrevem o que mudou, clientes usando GraphQL para buscar detalhes

### Boas práticas

1. **Documentação**: REST tem OpenAPI/Swagger, GraphQL é auto-documentado, SOAP tem WSDL
2. **Segurança**: Use HTTPS/WSS, autenticação (JWT, OAuth), rate limiting
3. **Versionamento**: REST usa `/v1/`, GraphQL usa schema evolution, SOAP usa namespaces
4. **Tratamento de erros**: HTTP status codes (REST), GraphQL errors, SOAP faults
5. **Performance**: Cache (REST), N+1 queries (GraphQL), connection pooling (SOAP/WebSocket)
6. **Monitoring**: Rastreie latência, erros, uso de banda
7. **Retry logic**: Especialmente importante para webhooks e WebSocket

### Tendências atuais

- **REST** continua dominante, mas evoluindo com melhores práticas
- **GraphQL** crescendo rapidamente em startups e aplicações modernas
- **SOAP** diminuindo, mantido apenas em sistemas legados
- **Webhooks** cada vez mais populares com infraestrutura moderna e serverless
- **WebSocket** essencial para qualquer aplicação que exija tempo real

### Próximos passos

Para aprofundar em cada tecnologia:

1. Implemente um pequeno projeto usando cada uma
2. Combine múltiplas em um projeto maior
3. Estude a documentação oficial
4. Explore ferramentas: Postman (REST), GraphQL Studio (GraphQL), SoapUI (SOAP)
5. Considere performance e escalabilidade do seu caso específico

Cada escolha tecnológica deve ser baseada nos requisitos específicos do seu projeto, não apenas em tendências. Uma combinação bem pensada dessas tecnologias pode oferecer uma solução robusta, escalável e eficiente.