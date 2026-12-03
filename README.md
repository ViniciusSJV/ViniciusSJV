# João Vinicius

**Engenheiro de Software Sênior** · Backend · Arquitetura de sistemas · Performance · Ferramentas de IA

Trabalho principalmente com C#, Python e Java. Nos projetos pessoais, uso Rust para explorar renderização gráfica, simulações e infraestrutura para agentes de IA.

---

### Em foco: Librarian

> Um hub de evidências sobre código para agentes de IA.

Agentes que leem código costumam *supor* como as partes se ligam. O [Librarian](https://github.com/ViniciusSJV/librarian) liga as chamadas como um compilador faria e entrega ao agente apenas o que se sustenta, deixando explícito o que não se sustenta.

- **Ligações com grau de certeza** (Rust e Python):
  - **linha cheia**: a ligação é afirmada pelo tipo;
  - **linha tracejada**: pode ser A ou B;
  - **lacuna**: não há evidência suficiente.
- **Honesto sobre o que não sabe**: quando não consegue ler algo, diz o quê e por quê, em vez de ficar calado.
  - um arquivo com erro de sintaxe não derruba a pergunta: vira um aviso com o caminho e a mensagem;
  - no Python, quando o leitor não distingue a escrita de um campo, a resposta é "não consigo ver", nunca "ninguém escreve";
  - cada aviso tem um nome fixo, num catálogo fechado e versionado; o agente que recebe um nome desconhecido o trata como lacuna, nunca como "nada a declarar";
  - fato aprovado por agente sai com esse selo; o selo de "revisado por pessoa" só aparece com prova de que foi uma pessoa.
- **Perguntas em linguagem natural**: encontra os nós de entrada no grafo, percorre os caminhos e entrega ao agente as fichas, os fatos validados, o workflow inteiro ou só os nós relevantes. Sempre com selos, lacunas e o que ficou de fora.
- **Humano no circuito**: quando falta evidência, o agente pede mais até três vezes. Sem resposta, uma pessoa decide, e o fato validado vai para o acervo, reaproveitado nas próximas perguntas.
- **Núcleo sem LLM**: não interpreta, não executa, não propõe. Impacto, performance, segurança/LGPD e documentação ficam com os agentes que consomem as evidências.

`Status: em desenvolvimento`

---

### Projetos

**IA e ferramentas**

| Projeto | Descrição |
|---|---|
| [Librarian](https://github.com/ViniciusSJV/librarian) | Engenharia de conhecimento e evidências sobre código para agentes de IA. |
| [Elementary School Teacher](https://github.com/ViniciusSJV/elementary-school-teacher) | Skill open source para explicar código e workflows em diferentes níveis de profundidade. |

**Gráficos e simulação**

| Projeto | Descrição |
|---|---|
| [Renderer](https://github.com/ViniciusSJV/renderer) | Ray tracer em Rust: renderização gráfica, algoritmos e otimização de CPU. |
| [Game of Life](https://github.com/ViniciusSJV/game-of-life-WebassemblyPlusRust) | Jogo da Vida de Conway com Rust e WebAssembly. |

**Jogos**

| Projeto | Descrição |
|---|---|
| [Rusty Checkers](https://github.com/ViniciusSJV/rustycheckers) | Jogo de damas em Rust, com foco em lógica e desempenho. |
| [Xadrez Angular](https://github.com/ViniciusSJV/xadrez-angular) | Jogo de xadrez com Angular. |

**Web e backend**

| Projeto | Descrição |
|---|---|
| [Static Map](https://github.com/ViniciusSJV/static-map) | Geração de mapas estáticos com marcações personalizadas. |
| [Flask + MySQL](https://github.com/ViniciusSJV/flask-python-with-mysql) | Aplicação backend com Python, Flask e MySQL. |

---

### Stack

| | |
|---|---|
| **Linguagens** | C# · Python · Java · Rust · JavaScript · TypeScript |
| **Dados** | PostgreSQL · MySQL |
| **Infra** | Docker · Kubernetes · Terraform |
| **IA** | Ollama · LangGraph |

---

### Contato

[GitHub](https://github.com/ViniciusSJV) · [Instagram](https://www.instagram.com/vinicius_jvs/) · [CodePen](https://codepen.io/viniciusSouza) · [Shadertoy](https://www.shadertoy.com/user/Vinicius_Jesus) · [E-mail](mailto:beatles.stz25@gmail.com)
