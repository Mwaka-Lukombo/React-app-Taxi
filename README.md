# TaxiApp - Aplicação React de Táxi

Uma aplicação completa de táxi em tempo real construída com React, Zustand, Google Maps e Tailwind CSS.

## 🚀 Funcionalidades

- **Autenticação**: Suporte para Passageiro e Motorista
- **Mapa em Tempo Real**: Integração com Google Maps
- **Localização Geográfica**: Rastreamento de localização do usuário
- **Solicitação de Corridas**: Passageiros podem solicitar corridas
- **Gerenciamento de Corridas**: Acompanhamento do status das corridas
- **Histórico de Corridas**: Registro de todas as corridas realizadas
- **Interface Responsiva**: Design adaptado para desktop e mobile

## 📋 Pré-requisitos

- Node.js (versão 14 ou superior)
- npm ou yarn
- Chave da API do Google Maps

## 🛠️ Instalação

### 1. Clonar o repositório

```bash
git clone git@github.com:Mwaka-Lukombo/React-app-Taxi.git
cd React-app-Taxi
```

### 2. Instalar dependências

```bash
npm install
```

### 3. Configurar variáveis de ambiente

Crie um arquivo `.env.local` na raiz do projeto:

```env
VITE_GOOGLE_MAPS_API_KEY=sua_chave_da_api_aqui
VITE_API_URL=http://localhost:3000/api
```

### 4. Executar a aplicação

```bash
npm run dev
```

A aplicação estará disponível em `http://localhost:5173`

## 📁 Estrutura do Projeto

```
src/
├── components/          # Componentes React reutilizáveis
│   ├── Cabecalho.jsx
│   ├── Login.jsx
│   ├── Mapa.jsx
│   ├── SolicitarCorrida.jsx
│   ├── DetalhesCorrida.jsx
│   └── HistoricoCorridas.jsx
├── pages/              # Páginas da aplicação
│   ├── PaginaPassageiro.jsx
│   └── PaginaMotorista.jsx
├── services/           # Serviços de API e integração
│   ├── apiService.js
│   └── googleMapsService.js
├── stores/             # Estado global com Zustand
│   └── taxiStore.js
├── hooks/              # Hooks customizados
│   └── index.js
├── App.jsx            # Componente principal
├── main.jsx           # Entry point
└── index.css          # Estilos globais
```

## 🔧 Configuração de Tecnologias

### Zustand
Store centralizado para gerenciar o estado global da aplicação:
- Autenticação
- Localização
- Corridas ativas
- Histórico

### Google Maps
Integração com Google Maps para:
- Visualizar localização em tempo real
- Desenhar rotas
- Calcular distâncias
- Geocodificação de endereços

### Tailwind CSS
Sistema de design responsivo e moderno com cores customizadas:
- Cor Primária: `#1F2937` (Cinza escuro)
- Cor Secundária: `#FCD34D` (Amarelo)
- Cor de Sucesso: `#10B981` (Verde)
- Cor de Perigo: `#EF4444` (Vermelho)

## 🚀 Uso

### Para Passageiros

1. Faça login com email e senha
2. Selecione "Passageiro" como tipo de usuário
3. Veja sua localização no mapa
4. Digite o endereço de destino
5. Selecione um motorista disponível
6. Solicite a corrida
7. Acompanhe a corrida em tempo real

### Para Motoristas

1. Faça login com email e senha
2. Selecione "Motorista" como tipo de usuário
3. Sua localização será exibida no mapa
4. Receba notificações de solicitações de corrida
5. Aceite ou recuse as corridas
6. Veja o histórico de corridas realizadas

## 🔌 Integração com Backend

A aplicação se comunica com um backend Node.js em `http://localhost:3000/api`.

Endpoints esperados:

```
POST   /api/autenticacao/login
POST   /api/autenticacao/registro
POST   /api/corridas/solicitar
GET    /api/motoristas/proximos
POST   /api/motoristas/localizacao
GET    /api/corridas/historico/:usuarioId
```

## 📦 Build para Produção

```bash
npm run build
```

Os arquivos otimizados estarão em `dist/`

## 🎨 Customização

### Cores da Aplicação

Edite `tailwind.config.js` para customizar as cores:

```javascript
colors: {
  primaria: '#1F2937',      // Cor principal
  secundaria: '#FCD34D',    // Cor secundária (amarelo)
  sucesso: '#10B981',       // Verde
  perigo: '#EF4444',        // Vermelho
}
```

### Variáveis de Ambiente

- `VITE_GOOGLE_MAPS_API_KEY`: Sua chave da API do Google Maps
- `VITE_API_URL`: URL do servidor backend

## 🤝 Contribuindo

1. Fork o repositório
2. Crie uma branch para sua feature (`git checkout -b feature/NovaFeature`)
3. Commit suas mudanças (`git commit -m 'Adicionar NovaFeature'`)
4. Push para a branch (`git push origin feature/NovaFeature`)
5. Abra um Pull Request

## 📄 Licença

Este projeto está sob a licença MIT.

## 👨‍💻 Autor

Desenvolvido por **Mwaka Lukombo**

## 📞 Suporte

Para suporte, abra uma issue no repositório.

---

**Feito com ❤️ usando React, Zustand e Google Maps**
