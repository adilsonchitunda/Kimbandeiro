
# Kimbandeiro Predictor

[Kimbandeiro Predictor Logo](https://github.com/adilsonchitunda/kimbandeiro-predictor/raw/main/img/logo.png)

*IA Avançada para Previsões de Crash Games*

Desenvolvido por Adilson Chitunda, o Kimbandeiro Predictor é uma ferramenta poderosa que utiliza inteligência artificial de última geração para analisar padrões, detectar tendências e fornecer previsões precisas para jogos de crash em casas de apostas como Bantubet, ElephantBet e PremierBet.

## 🚀 Funcionalidades

### 🤖 Inteligência Artificial Avançada
- **Rede Neural de 4 camadas** para aprendizado profundo
- **Detecção de Padrões** em tempo real
- **Análise Estatística** avançada
- **Modelo Ensemble** que combina múltiplas previsões
- **Aprendizado Adaptativo** contínuo

### 📊 Análise e Previsões
- Previsões em tempo real com indicadores de confiança
- Análise de tendências e padrões cíclicos
- Detecção de anomalias e valores atípicos
- Métricas detalhadas de desempenho
- Visualizações gráficas interativas

### 🌐 Recursos Comunitários
- **Aprendizado Coletivo** com dados de todos os usuários
- **Análise Cross-Platform** entre diferentes casas de apostas
- **Sinais Automáticos** baseados em padrões detectados
- **Estatísticas Comunitárias** agregadas

### 📱 Progressive Web App (PWA)
- Funciona offline
- Instalável como aplicativo nativo
- Notificações push
- Performance otimizada
- Design responsivo

## 🎯 Como Funciona

1. **Coleta de Dados**: O sistema coleta resultados de jogos de crash das principais casas de apostas
2. **Análise de Padrões**: A IA identifica padrões e tendências nos dados históricos
3. **Previsão**: Combina múltiplos modelos para gerar previsões precisas
4. **Aprendizado**: O sistema aprende continuamente com novos resultados
5. **Sinais**: Gera sinais automáticos quando detecta oportunidades

## 🛠️ Instalação

### Requisitos
- Navegador moderno com suporte a ES6+
- Conexão com internet (para sincronização de dados)
- Opcional: Firebase para persistência de dados

### Instalação Local

1. **Clone o repositório**
   ```bash
   git clone https://github.com/adilsonchitunda/kimbandeiro-predictor.git
   cd kimbandeiro-predictor
   ```

2. **Configure o Firebase**
   - Crie um projeto no [Firebase Console](https://console.firebase.google.com/)
   - Copie as credenciais para `js/firebase-config.js`
   - Habilite Firestore e Authentication

3. **Execute localmente**
   ```bash
   # Usando um servidor local
   python -m http.server 8000
   # Ou com Node.js
   npx http-server
   ```

4. **Acesse no navegador**
   ```
   http://localhost:8000
   ```

### Instalação como PWA

1. **Acesse o site**
   ```
   https://kimbandeiro-predictor.web.app
   ```

2. **Instale o aplicativo**
   - Chrome/Edge: Clique no ícone de instalação na barra de endereço
   - Firefox: Menu → Instalar
   - Safari: Compartilhar → Adicionar à Tela de Início

## 📖 Documentação

### Estrutura do Projeto

```
kimbandeiro-predictor/
├── index.html              # Página principal
├── 404.html               # Página de erro 404
├── manifest.json           # Manifesto do PWA
├── sw.js                  # Service Worker
├── js/
│   ├── firebase-config.js  # Configuração do Firebase
│   ├── neural-network.js   # Modelo de Rede Neural
│   ├── pattern-model.js    # Modelo de Padrões
│   ├── statistical-model.js # Modelo Estatístico
│   ├── ensemble-model.js   # Modelo Ensemble
│   ├── advanced-predictor.js # Predictor Principal
│   └── chat-ai.js         # IA do Chat
├── img/
│   ├── favicon.ico         # Ícone do site
│   ├── adilson.jpg        # Foto do desenvolvedor
│   ├── user-avatar.png    # Avatar padrão
│   └── apple-touch-icon.png # Ícone para PWA
└── README.md              # Este arquivo
```

### Modelos de IA

#### NeuralNetworkModel
- Implementa uma rede neural com 5 entradas
- Utiliza função de ativação LeakyReLU
- Aplica momentum para melhorar convergência
- Normaliza pesos para evitar explosão de gradientes

#### PatternModel
- Detecta padrões sequenciais nos resultados
- Aprende com resultados futuros esperados
- Aplica decaimento temporal para padrões antigos
- Combina múltiplos padrões para previsão

#### StatisticalModel
- Calcula múltiplas estatísticas (média, mediana, tendência)
- Aplica análise de volatilidade
- Detecta anomalias usando Z-score
- Usa percentis para previsões robustas

#### EnsembleModel
- Combina previsões de todos os modelos
- Adapta pesos baseado no desempenho
- Calcula confiança das previsões
- Detecta modelos underperforming

### API do Predictor

```javascript
import { AdvancedPredictor } from './js/advanced-predictor.js';

const predictor = new AdvancedPredictor();

// Fazer uma previsão
const prediction = await predictor.predict(history, allHousesData);
console.log(prediction.value, prediction.confidence);

// Aprender com um novo resultado
await predictor.learn(history, actualResult, allHousesData);

// Obter estatísticas
const stats = predictor.getStats();
console.log(stats);
```

### Chat IA

```javascript
import { CrashGameAI } from './js/chat-ai.js';

const ai = new CrashGameAI();

// Processar mensagem do usuário
const response = ai.processMessage("Qual a melhor estratégia?");
console.log(response);

// Obter sugestões
const suggestions = ai.getSuggestions();
console.log(suggestions);
```

## 🔧 Configuração

### Configuração do Firebase

1. **Crie um projeto Firebase**
   - Acesse [Firebase Console](https://console.firebase.google.com/)
   - Clique em "Adicionar projeto"
   - Siga as instruções de configuração

2. **Configure o Firestore**
   - No menu, vá para "Firestore Database"
   - Crie um banco de dados no modo teste
   - Configure as regras de segurança

3. **Configure o Authentication**
   - No menu, vá para "Authentication"
   - Habilite "Anônimo" no método de autenticação

4. **Atualize as credenciais**
   - Copie as chaves do projeto para `js/firebase-config.js`

### Variáveis de Ambiente

```javascript
// js/firebase-config.js
const firebaseConfig = {
  apiKey: "SUA_API_KEY",
  authDomain: "SEU_AUTH_DOMAIN",
  projectId: "SEU_PROJECT_ID",
  storageBucket: "SEU_STORAGE_BUCKET",
  messagingSenderId: "SEU_MESSAGING_SENDER_ID",
  appId: "SEU_APP_ID"
};
```

## 📱 Uso

### Interface Principal

1. **Selecione a Casa de Apostas**
   - Escolha entre Bantubet, ElephantBet ou PremierBet
   - Cada casa tem seu próprio histórico

2. **Insira Resultados Manualmente**
   - Digite o multiplicador de crash (ex: 2.45)
   - Clique em "Adicionar Resultado"
   - O sistema atualiza as previsões automaticamente

3. **Analise as Previsões**
   - Veja a previsão para o próximo jogo
   - Verifique o nível de confiança
   - Analise gráficos e estatísticas

4. **Sinais Automáticos**
   - O sistema gera sinais quando detecta padrões
   - Aceite ou rejeite sinais para melhorar a IA
   - Sinais são baseados em análise estatística

### Recursos Avançados

#### Modo Simples
- Ative para ver apenas previsões e histórico
- Oculta gráficos e estatísticas complexas
- Ideal para uso rápido e móvel

#### Alertas Personalizados
- Configure limiares de previsão
- Defina níveis de confiança
- Receba notificações quando condições são atendidas

#### Exportação de Dados
- Exporte histórico em CSV, JSON, PDF ou Excel
- Analise dados offline
- Compartilhe estatísticas com outros usuários

### Chat com IA

1. **Clique no ícone de chat**
   - Abre uma janela de conversa com a IA
   - Faça perguntas sobre estratégias e análises

2. **Tipos de Perguntas**
   - Estratégias para iniciantes
   - Gestão de banca
   - Análise de padrões
   - Casas de apostas recomendadas

3. **Respostas Personalizadas**
   - A IA responde baseada em contexto
   - Fornece sugestões acionáveis
   - Aprende com interações anteriores

## 🎨 Design

### Principais Características

- **Interface Moderna**: Design limpo e profissional
- **Modo Escuro**: Reduz fadiga visual
- **Responsivo**: Funciona em todos os dispositivos
- **Acessível**: Suporte a leitores de tela
- **Animado**: Transições suaves e feedback visual

### Cores e Temas

- **Primária**: `#6366f1` (Indigo)
- **Secundária**: `#8b5cf6` (Purple)
- **Sucesso**: `#10b981` (Emerald)
- **Aviso**: `#f59e0b` (Amber)
- **Perigo**: `#ef4444` (Red)

### Tipografia

- **Fonte Principal**: Inter (Google Fonts)
- **Pesos**: 400, 500, 600, 700, 800
- **Leitura**: Alta legibilidade em todos os tamanhos

## 🧪 Testes

### Testes Unitários

```bash
# Instalar dependências
npm install

# Executar testes
npm test
```

### Testes de Interface

```bash
# Testar interface com Cypress
npm run test:e2e

# Testar performance
npm run test:performance
```

### Testes de Compatibilidade

- Chrome/Chromium 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## 🚀 Implantação

### GitHub Pages

1. **Configure o repositório**
   ```bash
   git remote add origin https://github.com/adilsonchitunda/kimbandeiro-predictor.git
   git branch -M main
   git push -u origin main
   ```

2. **Habilite GitHub Pages**
   - Vá para Settings → Pages
   - Selecione branch `main`
   - Pasta `/docs`

### Firebase Hosting

1. **Instale Firebase CLI**
   ```bash
   npm install -g firebase-tools
   ```

2. **Faça login**
   ```bash
   firebase login
   ```

3. **Inicialize o projeto**
   ```bash
   firebase init hosting
   ```

4. **Implante**
   ```bash
   firebase deploy
   ```

### Vercel

1. **Conecte ao GitHub**
   - Acesse [vercel.com](https://vercel.com)
   - Importe o repositório do GitHub

2. **Configure variáveis de ambiente**
   - Adicione as credenciais do Firebase
   - Configure domínios personalizados

## 📈 Performance

### Otimizações

- **Lazy Loading**: Carrega recursos apenas quando necessário
- **Cache**: Armazena dados localmente para acesso rápido
- **Service Worker**: Funciona offline
- **Minificação**: Reduz tamanho dos arquivos
- **CDN**: Distribui conteúdo globalmente

### Métricas

- **LCP**: < 2.5s (Largest Contentful Paint)
- **FID**: < 100ms (First Input Delay)
- **CLS**: < 0.1 (Cumulative Layout Shift)
- **FCP**: < 1.8s (First Contentful Paint)

## 🔒 Segurança

### Práticas de Segurança

- **Validação de Entrada**: Sanitiza todos os dados do usuário
- **HTTPS**: Todo o tráfego é criptografado
- **CORS**: Restringe acesso a recursos externos
- **XSS Protection**: Previne ataques de cross-site scripting
- **CSRF Protection**: Protege contra falsificação de requisição

### Privacidade

- **Anonimização**: Dados dos usuários são anonimizados
- **Local Storage**: Dados sensíveis não são armazenados localmente
- **GDPR Compliance**: Segue regulamentações de privacidade
- **Transparência: Política de privacidade clara e acessível

## 🤝 Contribuição

### Como Contribuir

1. **Faça um Fork**
   ```bash
   git clone https://github.com/adilsonchitunda/kimbandeiro-predictor.git
   cd kimbandeiro-predictor
   ```

2. **Crie uma Branch**
   ```bash
   git checkout -b feature/nova-funcionalidade
   ```

3. **Faça Commit**
   ```bash
   git commit -am "Adiciona nova funcionalidade"
   ```

4. **Push para o Branch**
   ```bash
   git push origin feature/nova-funcionalidade
   ```

5. **Abra um Pull Request**

### Diretrizes

- **Código**: Siga o padrão estabelecido
- **Testes**: Inclua testes para novas funcionalidades
- **Documentação**: Atualize a documentação
- **Commits**: Mensagens de commit claras e concisas

### Licença

Este projeto está licenciado sob a MIT License - veja o arquivo [LICENSE](LICENSE) para detalhes.

## 📞 Suporte

### Como Obter Ajuda

1. **Documentação**: Consulte este README e os comentários no código
2. **Issues**: Abra uma issue no GitHub para bugs ou sugestões
3. **Discord**: Junte-se ao nosso servidor de comunidade
4. **Email**: Entre em contato com adilsonchitunda@gmail.com

### FAQ

**P: O Kimbandeiro Predictor garante ganhos?**
R: Não. Nenhuma ferramenta pode garantir ganhos em jogos de azar. Aumentamos suas chances com análise inteligente, mas jogue com responsabilidade.

**P: Meus dados estão seguros?**
R: Sim. Usamos criptografia de ponta a ponta e seguimos as melhores práticas de segurança. Seus dados são anonimizados e nunca compartilhados.

**P: Posso usar o predictor comercialmente?**
R: Para uso comercial, entre em contato para obter uma licença adequada. O uso pessoal é gratuito.

**P: Como citar o Kimbandeiro Predictor?**
R: Chitunda, A. (2024). Kimbandeiro Predictor: IA Avançada para Crash Games. GitHub Repository. https://github.com/adilsonchitunda/kimbandeiro-predictor

## 🙏 Agradecimentos

- **Comunidade**: Agradecemos a todos os usuários que contribuem com dados e feedback
- **Firebase**: Pela plataforma de backend poderosa e fácil de usar
- **Open Source**: Pelo ecossistema de ferramentas e bibliotecas
- **Testadores**: Agradecimentos especiais aos beta testers

## 📝 Changelog

### [1.0.0] - 2024-06-15
#### Adicionado
- Sistema de previsão com IA avançada
- Interface web moderna e responsiva
- Suporte a PWA e offline
- Chat com IA especializada
- Análise cross-platform
- Sinais automáticos

### [0.9.0] - 2024-05-20
#### Adicionado
- Modelos de rede neural e padrões
- Integração com Firebase
- Exportação de dados em múltiplos formatos
- Sistema de temas

### [0.8.0] - 2024-04-10
#### Adicionado
- Versão inicial do projeto
- Interface básica
- Coleta de dados manual

---

## 📄 Licença

[MIT License](LICENSE)

---

**Desenvolvido com ❤️ por Adilson Chitunda**

[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/adilsonchitunda)
[![Firebase](https://img.shields.io/badge/Firebase-FFCA28?style=for-the-badge&logo=firebase&logoColor=black)](https://firebase.google.com/)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)](https://developer.mozilla.org/pt-BR/docs/Web/JavaScript)
```
