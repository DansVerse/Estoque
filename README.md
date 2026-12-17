# StockFlow Pro — Controle de Estoque

Sistema web para organizar e controlar estoque com facilidade, com servidor local, atualização em tempo real e integração com planilhas Excel.

## Sobre o projeto

O StockFlow Pro foi criado para facilitar a rotina de quem controla estoque: em vez de depender só de planilhas soltas, o sistema centraliza os itens em uma interface web acessível pelo navegador, mantém os dados organizados e ainda gera/atualiza arquivos Excel para conferência e relatórios.

## Funcionalidades

- Cadastro e organização de itens de estoque
- Interface web acessível pelo navegador (localhost)
- Atualização em tempo real entre telas abertas (Socket.IO)
- Upload de arquivos para o sistema (Multer)
- Integração com Excel: modelo de planilha e script de atualização automática
- Inicialização simplificada no Windows com um clique (`iniciar.bat`), incluindo configuração do ambiente e abertura automática no navegador

## Tecnologias

- **Node.js + Express** — servidor do sistema
- **Socket.IO** — comunicação em tempo real
- **Multer** — upload de arquivos
- **HTML/CSS/JavaScript** — interface na pasta `public/`
- **Python (openpyxl, pandas, reportlab)** — atualização de planilhas e relatórios
- **JSON** — banco de dados local do estoque

## Estrutura do projeto

```
Estoque/
├── server.js            # Servidor Node.js (Express + Socket.IO)
├── public/              # Interface web
├── banco_estoque.json   # Dados do estoque
├── atualizar_excel.py   # Atualização de planilhas e relatórios
├── Estoque_Modelo.xlsx  # Modelo de planilha do estoque
├── iniciar.bat          # Configura o ambiente e inicia o sistema (Windows)
└── parar_servidor.bat   # Encerra o servidor
```

## Como executar

### Windows (forma simples)

1. Instale o [Node.js](https://nodejs.org) e o [Python 3](https://www.python.org).
2. Clone o repositório e abra a pasta do projeto.
3. Execute o arquivo `iniciar.bat`. Ele prepara o ambiente, instala as dependências e abre o sistema no navegador em `http://localhost:3000`.
4. Para encerrar, use o `parar_servidor.bat`.

### Manual

```bash
git clone https://github.com/DansVerse/Estoque.git
cd Estoque
npm install
npm start
```

Depois, acesse `http://localhost:3000` no navegador.

## O que aprendi com este projeto

- Criar um servidor web completo com Node.js e Express
- Sincronizar telas em tempo real com Socket.IO
- Integrar sistema web com planilhas Excel usando Python
- Automatizar a instalação e a inicialização para o usuário final no Windows

---

Desenvolvido por [Daniel dos Santos Silveira](https://github.com/DansVerse) — Técnico em Informática, Senac RS.
