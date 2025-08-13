# **INSTITUTO FEDERAL DE EDUCAÇÃO, CIÊNCIA E TECNOLOGIA DO RIO GRANDE DO NORTE**  
**2º Ano Informática para Internet - Vespertino**  
**Disciplina:** Programação Orientada a Objetos (POO)  
**Professor(a):** Max Miller  
**Alunos:** Marcos Gustavo da Silva Araújo e Jullyane Sandra Oliveira de Moura Medeiros  
**Turma:** 1V  

---

# **Documentação do Projeto: Super Voice Bros**  

## **1. Visão Geral**  
**Tecnologias Utilizadas:** Python + Pygame + Reconhecimento de Voz  

**Descrição:**  
*Super Voice Bros* é um jogo de plataforma 2D no estilo clássico de *Mario Bros*, com um diferencial inovador: o jogador controla o personagem utilizando **comandos de voz**. O objetivo é atravessar mundos perigosos e cheios de inimigos usando apenas a voz, exigindo clareza e precisão nos comandos falados.  

---

## **2. Descrição Detalhada do Projeto**  

### **2.1 Referência Criativa**  
*Super Voice Bros* é um jogo de plataforma fortemente inspirado no clássico *Super Mario Bros*, cuja criatividade, estilo visual e mecânicas marcaram profundamente a história dos videogames. Nosso projeto surge como uma **homenagem a esse ícone**, trazendo elementos similares — como a progressão por fases, os desafios com obstáculos e inimigos, e o estilo visual retrô —, mas com uma proposta inovadora: **o controle por voz**.  

Neste jogo, o jogador realiza ações como **correr, pular e interagir** com o ambiente por meio de comandos vocais, o que proporciona uma experiência interativa única e desafiadora. *Super Voice Bros* busca unir a nostalgia dos jogos clássicos com a inovação tecnológica atual, oferecendo uma releitura moderna de uma fórmula consagrada.  

### **2.2 Acessibilidade e Inclusão**  
*Super Voice Bros* não é apenas uma releitura moderna de um clássico; ele também representa um **avanço em acessibilidade** nos jogos eletrônicos. O controle por voz pode beneficiar jogadores com limitações motoras, além de tornar a experiência mais **inclusiva e interativa**. O jogo busca se adaptar a diferentes tons de voz e ambientes, proporcionando jogabilidade estável para uma ampla gama de usuários.  

### **2.3 O que é o Super Voice Bros?**  
*Super Voice Bros* é um jogo de plataforma onde o personagem é controlado **unicamente pela voz**. Utilizando bibliotecas de reconhecimento de fala, o jogo responde a comandos vocais como **"pular", "correr", "parar"** e outros, oferecendo uma experiência imersiva e acessível.  

---

### **2.4 Funcionalidades e Mecânicas Principais**  

#### **Comandos de voz e movimentos:**  
- **"Pular"** – salto simples  
- **"Correr"** – acelera o personagem  
- **"Agachar"** – abaixa o personagem  
- **"Parar"** – congela o personagem  
- **"Super salto"** – salto maior e mais longo  
- **"Ataque"** – ataque giratório contra inimigos  
- **Comando de eco (ação especial)**  

#### **Reconhecimento de voz avançado:**  
- Interpreta entonação vocal (ex: gritar = salto maior)  
- Detecta comandos simultâneos (ex: correr + pular)  
- Configuração de sensibilidade adaptável ao ambiente  

#### **Desafios e fases:**  
- Obstáculos, inimigos e plataformas móveis  
- Fases com dificuldade progressiva  
- Bônus por combos de comandos bem executados  

#### **Sistema de jogo:**  
- Detecção de colisões com inimigos e obstáculos  
- Sistema de pontuação dinâmica baseado na performance vocal  

#### **Interface gráfica:**  
- Estilo retrô com animações leves  
- Exibição de pontuação, fase atual, comandos detectados e status do microfone  
- Telas personalizadas de início, pausa e game over  

#### **Extras:**  
- Efeitos sonoros para pulos, danos, vitórias e derrotas  
- Gravação de recordes e configurações em arquivo JSON  
- Compatível com diversos microfones e ambientes de som  

---

### **2.5 Personagens sugeridos**  
Os personagens de *Super Voice Bros* foram criados com base em arquétipos clássicos de jogos de plataforma, especialmente do universo *Super Mario Bros*, mas adaptados à proposta vocal do jogo.  

#### **Voko – O Herói**  
- **Função:** Protagonista controlado por comandos de voz  
- **Inspiração:** Mario  
- **Design sugerido:**  
  - Corpo simples (retângulo ou oval)  
  - Cabeça com boné e fone de ouvido  
  - Olhos e boca expressivos  
  - Paleta: vermelho, azul e branco  

#### **Glitchy – Inimigo Comum**  
- **Função:** Obstáculo básico nas fases  
- **Inspiração:** Goomba  
- **Design sugerido:**  
  - Forma: quadrado ou retângulo distorcido  
  - Textura: efeito de “pixels quebrados” ou estática  
  - Cores: cinza, preto e vermelho  
  - Animação: tremores ou piscada  

#### **Buzzik – Inimigo Voador**  
- **Função:** Inimigo aéreo que interfere com comandos  
- **Inspiração:** Koopa voador  
- **Design sugerido:**  
  - Forma: oval com asas triangulares  
  - Detalhes: linhas de som saindo da boca  
  - Cores: amarelo, laranja e branco  
  - Movimento: voa em padrão de onda  

#### **Mutez – Vilão Principal**  
- **Função:** Chefe final que tenta silenciar todos os mundos  
- **Inspiração:** Bowser  
- **Design sugerido:**  
  - Corpo: grande retângulo ou quadrado com expressão intimidadora  
  - Boca: símbolo de "mute" (um X ou risco sobre os lábios)  
  - Cores: preto, roxo escuro, vermelho  
  - Animação: pode lançar “ondas de silêncio” (efeitos visuais simples)  

> **Importante:** Mutez aparece na fase bônus final do jogo, tornando essa fase o grande desafio final.  

---

## **Estrutura do Projeto**

```bash
super_voice_bros/
│
├── main.py               # Arquivo principal
├── voice_control.py      # Padrões de reconhecimento de voz
├── player.py             # Lógica do personagem e movimentos
├── enemies.py            # Gerenciamento dos inimigos
├── levels/               # Estrutura e dados das fases
├── assets/               # Imagens, sons e fontes
│   ├── images/           # Sprites e elementos visuais
│   ├── sounds/           # Efeitos sonoros e música
│   └── fonts/            # Tipografias do jogo
└── utils.py              # Funções auxiliares e ferramentas

text

---

## **3. Etapas de Entrega (Cronograma Detalhado)**  

| Etapa | Descrição | Período |
|-------|-----------|---------|
| **1** | Protótipo Básico (Pygame + reconhecimento de voz) | Semanas 1-2 |
| **2** | Lógica do Jogo (inimigos, colisões, comandos simultâneos) | Semanas 3-4 |
| **3** | Polimento (gráficos, sons, sensibilidade de voz) | Semana 5 |
| **4** | Testes e Entrega Final (correção de bugs) | Semana 6 |

---

## **4. Requisitos Técnicos**  
### **4.1 Exemplo de dependências (`requirements.txt`)**  
```python
pygame==2.5.2
SpeechRecognition==3.10.0
pyaudio==0.2.13