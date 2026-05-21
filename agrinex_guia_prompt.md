# 🌱 Agrinex — Guia Completo de Empresa e Produto

> **Este documento é o guia de referência para geração de código, design e conteúdo do aplicativo Agrinex.**
> Cole este arquivo junto com os arquivos do projeto ao iniciar qualquer conversa com o Claude.

---

## 1. QUEM É A AGRINEX

### Missão
A Agrinex existe para levar **tecnologia acessível ao campo**. Nossa missão é dar ao pequeno agricultor e à agricultura familiar brasileira as mesmas ferramentas que grandes produtores têm — mas de forma simples, barata e que funcione na realidade deles.

### O problema que resolvemos
O pequeno agricultor brasileiro enfrenta três grandes dificuldades no dia a dia:
- **Falta de informação técnica** confiável e regionalizada sobre plantio, clima e pragas
- **Ausência de tecnologia acessível** — as soluções existentes são caras ou complicadas demais
- **Conectividade limitada** — muitas propriedades rurais têm internet fraca ou intermitente

A Agrinex resolve exatamente isso.

### Valores da empresa
| Valor | O que significa na prática |
|-------|---------------------------|
| **Acessibilidade** | Preços justos e linguagem simples para quem tem pouca intimidade com tecnologia |
| **Confiança** | Dados reais, regionalizados e atualizados — sem achismo |
| **Inclusão** | O agricultor familiar é o centro de tudo, não um público secundário |
| **Praticidade** | Cada funcionalidade resolve um problema real do campo |
| **Integração** | App e sensores físicos funcionam juntos em uma só plataforma |

### Slogan
> **"Tecnologia no campo, colheita no futuro."**

---

## 2. PRODUTOS E SERVIÇOS

### 📱 Aplicativo Agrinex
Aplicativo móvel para Android e iOS com foco total no pequeno produtor rural. Funciona mesmo com internet limitada (modo offline para funções essenciais).

**Modelo de assinatura:**
- **Versão Gratuita** — funcionalidades básicas sem custo
- **Versão Completa (paga)** — assinatura mensal com acesso a todos os recursos

### 🔌 Sensores Físicos
Vendidos separadamente ou em kit com parcelamento acessível. Integram-se diretamente ao aplicativo via Bluetooth/Wi-Fi.

- **Sensor de Umidade do Solo** — monitora em tempo real e recomenda quando irrigar
- **Sensor de Temperatura do Solo** — alerta sobre risco de geada e condições ideais de plantio

### 🤝 Parcerias
- Cooperativas agrícolas
- Órgãos governamentais e de extensão rural (como Embrapa, Emater)

---

## 3. PÚBLICO-ALVO

**Perfil principal:**
- Pequenos agricultores e agricultores familiares brasileiros
- Faixa etária diversa — de jovens rurais a produtores mais experientes
- Baixo ou médio nível de familiaridade com tecnologia e smartphones
- Propriedades de pequeno porte, geralmente no interior do Brasil
- Conectividade limitada — 3G ou Wi-Fi instável

**O que esse público precisa:**
- Linguagem clara, sem termos técnicos
- Interface simples, com poucos cliques para chegar à informação
- Ícones e imagens que ajudem a entender sem precisar ler muito
- Respostas rápidas e diretas — o produtor está no campo, não tem tempo a perder

---

## 4. IDENTIDADE VISUAL E TOM DE COMUNICAÇÃO

### Paleta de cores sugerida
| Uso | Cor |
|-----|-----|
| Cor principal | Verde-campo (`#2E7D32` ou similar) |
| Cor secundária | Marrom terra (`#5D4037` ou similar) |
| Destaque/alerta | Amarelo-sol (`#F9A825` ou similar) |
| Fundo | Branco ou bege claro |
| Texto | Cinza escuro ou preto |

> O design deve remeter ao campo, à natureza e à confiança — sem ser antiquado. Moderno, mas familiar.

### Tom de comunicação
- **Formal, porém acessível** — como um técnico agrícola que fala de igual para igual com o produtor
- **Direto e objetivo** — frases curtas, sem rodeios
- **Encorajador** — celebra conquistas do agricultor, não trata tecnologia como algo assustador
- **Sem termos técnicos** — se precisar usar um termo técnico, explicar imediatamente ao lado

### O que NUNCA fazer na comunicação
- Usar jargão de tecnologia ("dashboard", "insights", "analytics") sem explicação
- Tom condescendente ou que pareça que o app é "para quem não sabe nada"
- Interfaces lotadas de informação — menos é mais para esse público

---

## 5. O APLICATIVO — FUNCIONALIDADES

### 5.1 Tela Inicial (Home)
A tela principal deve mostrar de forma **rápida e visual** o essencial do dia:

- Saudação personalizada com o nome do agricultor
- Clima atual e previsão para os próximos 3 dias (localizada por GPS ou CEP)
- Status dos sensores conectados (umidade e temperatura do solo)
- Alertas e notificações importantes em destaque (pragas, chuva forte, geada)
- Acesso rápido às principais seções

> **Princípio de design:** O produtor acorda, abre o app e em 10 segundos já sabe como está o campo.

---

### 5.2 Previsão Climática Localizada
- Previsão hora a hora e para os próximos 7 dias
- Dados regionalizados por município — não por estado inteiro
- Indicadores simples: ☀️ sol, 🌧️ chuva, 🌬️ vento, 🥶 frio, 🌡️ calor
- Alertas automáticos de eventos extremos (geada, granizo, seca prolongada)
- Histórico climático dos últimos 30 dias

---

### 5.3 Dicas de Plantio
- Filtrável por **cultura** (milho, feijão, soja, mandioca, tomate, etc.) e por **estação do ano**
- Calendário de plantio regional — indica os melhores meses para cada cultura na região do usuário
- Orientações sobre preparo do solo, espaçamento e adubação em linguagem simples
- Conteúdo atualizado por especialistas agrícolas

---

### 5.4 Alertas de Pragas e Doenças
- Lista de pragas e doenças comuns para cada cultura cadastrada pelo usuário
- Alertas baseados em condições climáticas favoráveis ao surgimento de pragas
- Identificação por foto (câmera do celular) — o agricultor tira uma foto da planta e o app sugere o problema
- Orientação sobre como agir (produtos permitidos, doses, cuidados)

---

### 5.5 Preços Agrícolas
- Acompanhamento dos preços de mercado das principais culturas (soja, milho, feijão, café, etc.)
- Dados por região e por mercado local quando disponível
- Gráfico simples de variação de preço nos últimos 30/90 dias
- Alerta quando o preço atingir uma meta definida pelo próprio agricultor

---

### 5.6 Irrigação Inteligente
- Recomendação de quando irrigar baseada em:
  - Dados do sensor de umidade do solo (se conectado)
  - Previsão de chuva para os próximos dias
  - Cultura e estágio de crescimento cadastrados
- Histórico de irrigação registrado pelo usuário
- Estimativa de economia de água em comparação com irrigação sem monitoramento

---

### 5.7 Sensores Integrados
- Painel de monitoramento em tempo real dos sensores conectados
- **Sensor de Umidade:** nível atual, gráfico das últimas 24h, alerta de solo muito seco ou encharcado
- **Sensor de Temperatura:** temperatura atual, mínima e máxima do dia, alerta de risco de geada
- Histórico de 30 dias exportável
- Configuração de alertas personalizados (ex: "me avise se a umidade cair abaixo de 30%")

---

### 5.8 Minha Propriedade (Perfil / Cadastro)
- Cadastro de nome, localização (município), e culturas plantadas
- Registro de talhões/áreas com nome e tamanho
- Associação de cada talhão a uma cultura e a sensores físicos
- Histórico de atividades por talhão

---

### 5.9 Modo Offline
As seguintes funcionalidades devem funcionar **sem internet**:
- Visualização dos últimos dados de clima baixados
- Leitura dos sensores via Bluetooth local
- Acesso às dicas de plantio já carregadas
- Registro de atividades (sincroniza quando voltar a ter conexão)

---

### 5.10 Notificações
- Configuráveis pelo usuário — ele escolhe o que quer receber
- Horários de envio respeitam a rotina rural (manhã cedo e entardecer, por padrão)
- Linguagem simples e direta: *"🌧️ Chuva prevista amanhã — você pode adiar a irrigação de hoje."*

---

## 6. ARQUITETURA TÉCNICA DO PROJETO

O projeto está configurado como uma aplicação **React + TypeScript + Vite + Tailwind CSS**, usando componentes **shadcn/ui** e **Radix UI**. Os arquivos fornecidos formam o projeto base para o protótipo do aplicativo.

### Arquivos do projeto
| Arquivo | Função |
|---------|--------|
| `index.html` | Ponto de entrada HTML da aplicação |
| `vite.config.ts` | Configuração do Vite (bundler), com aliases `@` para `/src` e suporte a assets Figma |
| `package.json` | Dependências do projeto (React 18, Tailwind 4, shadcn/ui, Recharts, Lucide, etc.) |
| `postcss_config.mjs` | Configuração do PostCSS para o Tailwind |
| `default_shadcn_theme.css` | Tema padrão shadcn/ui com variáveis CSS de cores e tipografia |
| `pnpm-workspace.yaml` | Configuração do workspace pnpm |

### Bibliotecas principais disponíveis
- **UI:** shadcn/ui, Radix UI, Tailwind CSS 4
- **Ícones:** Lucide React, MUI Icons
- **Gráficos:** Recharts
- **Animações:** Motion (Framer Motion)
- **Formulários:** React Hook Form
- **Navegação:** React Router 7
- **Utilitários:** date-fns, clsx, tailwind-merge

### Convenções de código
- Usar **componentes funcionais** com hooks do React
- Aliases de importação: `@/components`, `@/lib`, `@/assets`
- Estilização via **classes Tailwind** com variáveis CSS do tema shadcn
- Assets de imagem em `/src/assets/`
- Ponto de entrada da aplicação: `/src/main.tsx`

---

## 7. INSTRUÇÕES PARA O CLAUDE

Ao gerar código ou conteúdo para a Agrinex, siga sempre estas diretrizes:

### Para código (React/TypeScript)
1. Use os componentes shadcn/ui quando disponíveis antes de criar do zero
2. Siga o tema de cores da Agrinex — prefira verde, marrom e amarelo
3. Priorize **legibilidade e simplicidade visual** — menos elementos, mais clareza
4. Textos em **português brasileiro**, linguagem simples
5. Use ícones do Lucide que façam sentido para o contexto agrícola (ex: `Sun`, `CloudRain`, `Thermometer`, `Droplets`, `Leaf`)
6. Componentes devem ser responsivos e pensados para **tela de celular** (mobile-first)
7. Nomes de variáveis e componentes podem ser em inglês (padrão de código), mas labels e textos exibidos ao usuário sempre em português

### Para textos e conteúdo
1. Sempre usar linguagem acessível, como se explicando para alguém com pouca familiaridade com tecnologia
2. Evitar palavras como: "dashboard", "analytics", "insights", "interface", "features"
3. Preferir: "painel", "acompanhamento", "informações", "tela", "funções"
4. Tom encorajador e positivo — o app é um aliado do agricultor, não uma ferramenta intimidadora

### Para design/layout
1. Hierarquia visual clara — o que é mais importante deve ser maior e mais destacado
2. Muito espaçamento — não sobrecarregar a tela
3. Ícones grandes e reconhecíveis — esse público precisa de apoio visual
4. Botões grandes e fáceis de tocar
5. Feedback visual claro para todas as ações (loading, sucesso, erro)

---

*Documento gerado para uso interno da Agrinex. Versão 1.0.*
