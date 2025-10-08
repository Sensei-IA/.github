# 🥋 Sensei AI

Bem-vindos ao repositório oficial da **Sensei AI**! Este é o seu ponto de partida para explorar, contribuir e aprender com nossa plataforma de análise inteligente para artes marciais.

## 💡 O que é a Sensei AI?

A Sensei AI é uma **plataforma inovadora** que transforma vídeos de treinos e lutas em insights práticos para alunos e professores de artes marciais, com foco especial em **análise automática de desempenho técnico** e **geração de highlights** que melhoram o treino, feedback e evolução.

Nossa missão é democratizar o acesso à análise técnica avançada para academias de jiu-jitsu, judô, MMA, taekwondo e karatê no Brasil.

## 🎯 Informações sobre a Sensei AI

### 1) Essence

- Sensei AI é uma plataforma que transforma vídeos de treinos e lutas em insights práticos para alunos e professores de artes marciais.
- Foco inicial: academias de jiu-jitsu, judô, MMA, taekwondo e karatê no Brasil.
- Proposta: análise automática de desempenho técnico + highlights que melhoram treino, feedback e evolução.

### 2) Strategic statements

- **Missão**: tornar a análise técnica acessível e útil para qualquer academia.
- **Visão**: ser a referência em análise de vídeo para esportes de combate na América Latina.
- **Valores**: simplicidade, precisão prática, parceria com quem está no tatame.

### 3) Positioning and product thesis

- **Posição**: "o Hudl para artes marciais" com foco em academias e campeonatos locais.
- **Tese**: pose estimation e detecção de eventos já viáveis em hardware acessível permitem gerar estatísticas claras e cortes automáticos com baixo custo.
- **Diferenciação**: insights orientados a treino de combate, não genéricos de fitness.

### 4) Portfolio and product pillars

1. **Captura e upload de lutas** (mobile ou web) com fluxo simples.
2. **Análise automática**: pose estimation + detecção de transições e momentos-chave.
3. **Entrega de valor**: highlights, estatísticas por luta e por aluno, comparativos de evolução.
4. **Operação enxuta**: stack low-cost e possibilidade de edge/colab para reduzir custos.

## 📚 O que você encontra neste repositório

Este repositório contém diversos recursos essenciais:

- **Backend Python**: API Flask com processamento de vídeo usando MediaPipe e OpenCV
- **Frontend React**: Interface moderna com TanStack Router e Shadcn/ui
- **Processamento de IA**: Detecção de poses, análise de transições e geração de estatísticas
- **Documentação completa**: Guias detalhados, tutoriais e referências da API
- **Docker Setup**: Configuração containerizada para desenvolvimento e produção

## 🚀 Tecnologias Utilizadas

### Backend
- **Python 3.10+** com Flask
- **MediaPipe** para detecção de poses
- **OpenCV** para processamento de vídeo
- **FFmpeg** para manipulação de mídia

### Frontend
- **React 18** com TypeScript
- **TanStack Router** para roteamento
- **Shadcn/ui** para componentes
- **Tailwind CSS** para estilização
- **Vite** para build e desenvolvimento

### Infraestrutura
- **Docker** e Docker Compose
- **Nginx** para proxy reverso
- **Sistema de arquivos** para armazenamento

## 🤝 Como contribuir

Acreditamos no poder da comunidade open source e toda contribuição é muito bem-vinda! Aqui está como você pode participar:

### 🚀 Primeiros passos

1. **Explore o repositório** e entenda a estrutura do projeto
2. **Identifique issues** que despertam seu interesse
3. **Comece a trabalhar** na solução
4. **Sugira melhorias** através de novas issues

### 🔄 Fluxo de contribuição

1. Faça um **fork** do repositório
2. Crie uma **branch** para sua feature/correção
3. Desenvolva sua solução
4. Abra um **Pull Request** com descrição clara das mudanças
5. Nossa equipe revisará e validará sua contribuição o mais rápido possível

### 🛠️ Setup de Desenvolvimento

#### Pré-requisitos
- Node.js 18+
- Python 3.10+
- FFmpeg
- Git

#### Instalação Rápida
```bash
# Clone o repositório
git clone https://github.com/seu-usuario/sensei-ai.git
cd sensei-ai

# Execute o script de setup
chmod +x setup.sh
./setup.sh
```

#### Executando o Projeto
```bash
# Backend (Terminal 1)
cd backend
source venv/bin/activate
python api/app.py

# Frontend (Terminal 2)
cd frontend
npm run dev
```

## 📊 Funcionalidades Atuais

### ✅ Implementado
- Upload de vídeos de lutas
- Detecção de poses usando MediaPipe
- Análise de transições pé/chão
- Geração de estatísticas básicas
- Interface de visualização de resultados
- Sistema de highlights automáticos

### 🚧 Em Desenvolvimento
- Suporte para múltiplos lutadores
- Análise de técnicas específicas
- Comparativos de evolução
- Dashboard para academias
- API para integração com sistemas existentes

## 🌟 Casos de Uso

### Para Academias
- **Análise de treinos**: Identifique pontos de melhoria nos alunos
- **Preparação para competições**: Analise lutas anteriores dos oponentes
- **Feedback personalizado**: Dados objetivos para orientar o treino

### Para Atletas
- **Acompanhamento de evolução**: Veja seu progresso ao longo do tempo
- **Highlights automáticos**: Reviva os melhores momentos das suas lutas
- **Análise técnica**: Entenda suas forças e fraquezas

### Para Treinadores
- **Relatórios detalhados**: Dados precisos sobre o desempenho dos alunos
- **Comparação entre atletas**: Identifique padrões e diferenças
- **Planejamento de treinos**: Use dados para criar treinos mais eficazes


## 🧪 Testando a Plataforma

### Vídeos de Teste
- Use vídeos de lutas reais (jiu-jitsu, judô, MMA)
- Formatos suportados: MP4, MOV, AVI
- Duração recomendada: 2-10 minutos
- Resolução mínima: 720p

### Métricas de Sucesso
- ✅ Upload de vídeo completado
- ✅ MediaPipe detecta poses em 80%+ dos frames
- ✅ Diferenciação pé/chão com 70%+ de precisão
- ✅ Processamento < 10 minutos para vídeo de 5 minutos
- ✅ Estatísticas exibidas corretamente

## 🐛 Troubleshooting

### Problemas Comuns
- **FFmpeg not found**: Instale o FFmpeg no seu sistema
- **Port 5000 already in use**: Mude a porta ou mate o processo
- **ModuleNotFoundError**: Ative o ambiente virtual Python
- **Frontend não conecta**: Verifique as variáveis de ambiente

## 📝 Licença

Este projeto está sob licença MIT. Veja o arquivo [LICENSE](LICENSE) para mais detalhes.

## 🌟 Junte-se à revolução

Venha fazer parte da comunidade Sensei AI e ajude-nos a **revolucionar o treino de artes marciais** com tecnologia!

---

**Dúvidas?** Entre em contato conosco via [Issues](https://github.com/seu-usuario/sensei-ai/issues) ou [Discord](https://discord.gg/sensei-ai)!

**Desenvolvido com 💙 para a comunidade de artes marciais**
