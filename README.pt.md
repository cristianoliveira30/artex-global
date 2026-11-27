<div align="center">

# ARTEX — Edição Global

**Um sistema autônomo de teste de intrusão (pentest) conduzido por múltiplos agentes de LLM** (backend em Go + frontend em Next.js)

A interface e a saída gerada usam inglês por padrão, e **podem ser trocadas para coreano, chinês, espanhol ou japonês em Configurações (Sistema → Configurações → Idioma de exibição).** Trocar o idioma também muda o idioma dos relatórios, resumos e respostas de chat gerados pelos agentes. Esta tradução para português (Brasil) é **só desta documentação**: a interface do produto ainda não tem português como idioma selecionável.

[English](README.md) · [한국어](README.ko.md) · [中文](README.zh.md) · [Español](README.es.md) · [日本語](README.ja.md) · Português

[![ci](https://github.com/jiwoochris/artex-global/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/jiwoochris/artex-global/actions/workflows/ci.yml) [![detections](https://github.com/jiwoochris/artex-global/actions/workflows/detections.yml/badge.svg?branch=main)](https://github.com/jiwoochris/artex-global/actions/workflows/detections.yml) [![web](https://github.com/jiwoochris/artex-global/actions/workflows/web.yml/badge.svg?branch=main)](https://github.com/jiwoochris/artex-global/actions/workflows/web.yml) [![license: AGPL-3.0](https://img.shields.io/badge/license-AGPL--3.0-blue.svg)](LICENSE)

</div>

---

> ## 🚨 Aviso de segurança e uso indevido — leia isto primeiro
>
> **Este repositório é publicado para uso só em ambientes autorizados, e só para construir capacidade de defesa e de detecção.**
>
> O ARTEX é uma ferramenta ofensiva autônoma poderosa o bastante para conduzir um ataque do reconhecimento até a intrusão e a exfiltração de dados com pouca intervenção humana, e por isso o dano de um uso indevido é proporcionalmente grande. Em outubro de 2026, vários veículos de imprensa coreanos relataram que investigadores encontraram indícios de que o ARTEX original (upstream) foi usado em vazamentos de dados pessoais contra instituições financeiras coreanas; a investigação segue em andamento. Esta edição global não é publicada para ajudar atacantes. Seu propósito é ajudar quem defende a entender como esses ataques autônomos de IA funcionam e a construir a capacidade de detectá-los e bloqueá-los.
>
> - **Uso não autorizado é crime em si mesmo.** Não rode nenhuma varredura, sondagem ou exploração contra sistemas que você não possui ou para os quais não tenha autorização explícita e por escrito. Na República da Coreia, a intrusão não autorizada em uma rede de informação e comunicação viola a Lei de Redes (정보통신망법), e a Lei de Proteção de Informações Pessoais (개인정보보호법) também se aplica quando há dado pessoal envolvido.
> - **Não ataque serviços ativos nem bens de terceiros.** Valide só em ambientes de aprendizado, pesquisa e localmente isolados que você possui (alvos propositalmente vulneráveis, como o OWASP Juice Shop ou o DVWA).
> - **Leia isto do ponto de vista de quem defende.** Este repositório também reúne material de defesa e de detecção, como assinaturas de detecção e checklists de hardening, para ataques autônomos de IA. → **[Guia de Defesa e Detecção](docs/defense-en.md)** (também em [coreano](docs/defense-ko.md))
>
> Se você não concorda com este aviso e com as [restrições de uso e o aviso de isenção de responsabilidade](#licença-e-isenção-de-responsabilidade) abaixo, não baixe nem use este repositório.

---

> **Este repositório é uma edição localizada do projeto chinês de código aberto [Autumn-27/ARTEX](https://github.com/Autumn-27/ARTEX) (AGPL-3.0 · repositório original hoje inacessível, conferido em 2026-10), adaptada para que usuários e equipes do mundo todo possam adotá-la como está.** Para preservar o desempenho de decisão dos agentes, os prompts internos de raciocínio continuam no idioma original, e só a saída voltada ao usuário (achados, resumos, relatórios, respostas de chat) é forçada para o idioma selecionado (inglês por padrão). Veja ["Por que uma edição global"](#por-que-uma-edição-global) abaixo para o raciocínio por trás disso.

O ARTEX é um sistema em que vários agentes de LLM conduzem autonomamente um teste de intrusão: eles **decompõem objetivos sozinhos, executam ferramentas reais e acumulam os ativos e as vulnerabilidades descobertos em um grafo** à medida que avançam. Um único binário em Go traz o frontend em Next.js embutido, e todos os dados ficam no PostgreSQL.

> **Nota sobre o idioma desta edição.** Este fork torna o produto utilizável em cinco idiomas — **inglês (padrão), coreano, chinês, espanhol e japonês** — selecionáveis em Configurações. A saída voltada ao usuário é forçada para o idioma escolhido, enquanto os prompts internos de raciocínio dos agentes continuam no idioma original, para preservar o desempenho medido nos testes. Veja [Configuração](#configuração) para como o idioma de saída é imposto por uma diretriz fixa no código.

---

## ⚠️ Leia primeiro — uso autorizado e aviso legal

O ARTEX só pode ser usado **contra alvos que você possui ou para os quais tenha autorização explícita e por escrito.** Qualquer varredura, sondagem ou exploração além do escopo autorizado pode, ela mesma, ser ilegal.

- Na República da Coreia, invadir ou perturbar sem autorização a rede de informação e comunicação de terceiros viola a **Lei de Promoção do Uso de Redes de Informação e Comunicação e Proteção de Informações** (정보통신망법).
- Dado pessoal coletado ou exposto durante um teste de intrusão está sujeito à **Lei de Proteção de Informações Pessoais** (개인정보보호법) da Coreia. Mesmo com autorização, trate o acesso, a retenção e a exclusão de dado pessoal com cuidado.
- Onde quer que você esteja, cumpra as leis da sua própria jurisdição sobre segurança de rede, proteção de dados e crimes de informática.
- Use isto para **aprendizado, pesquisa e verificação em ambientes localmente isolados.** Antes de mirar qualquer sistema externo ativo, garanta autorização por escrito e um escopo e uma janela de tempo combinados.

Os termos completos da licença, as restrições de uso e o aviso de isenção de responsabilidade estão na seção [Licença e isenção de responsabilidade](#licença-e-isenção-de-responsabilidade) abaixo. Usar esta ferramenta constitui sua concordância com esses termos.

---

## Por que uma edição global

O ARTEX original (upstream) tem os prompts, a interface e a documentação inteiramente em chinês, o que dificultava a leitura dos resultados e o compartilhamento com a equipe para quem não lê chinês. Esta edição busca:

- **Localizar a saída** — os achados, resumos de fatos, relatórios finais e respostas de chat que os agentes mostram a uma pessoa são forçados para o idioma selecionado (inglês por padrão; coreano, chinês, espanhol e japonês selecionáveis). Comandos, payloads, código, URLs e logs brutos são necessários para a análise e ficam na forma original.
- **Preservar o desempenho** — os prompts internos de raciocínio (o corpo da instrução comportamental) que conduzem o julgamento dos agentes **não** são traduzidos. O comportamento medido no idioma original é mantido intacto, e só o idioma da saída muda, evitando a perda de qualidade que a tradução introduziria.
- **Deixar claros os limites legais** — o aviso de "só no escopo autorizado" é declarado com clareza, junto de avisos específicos da Coreia sobre a lei de redes e de privacidade (os mantenedores estão baseados na Coreia); a lei do lugar onde você opera também se aplica.
- **Suportar diversas pilhas de LLM** — o provedor de LLM pode ser trocado de um modelo de ponta para qualquer endpoint compatível com OpenAI (modelos nacionais ou abertos). Veja [Configuração](#configuração).

> Os limites e a política de design desta edição multilíngue estão documentados em mais detalhe nas notas de trabalho do repositório. Para facilitar a comparação com o repositório original, o documento chinês original é preservado como [`README.zh.md`](README.zh.md).

---

## Capturas de tela

As três telas abaixo mostram a interface padrão em inglês (trocável para coreano, chinês, espanhol e japonês em Configurações). Os dados vêm de um sandbox local e isolado: todo alvo é o domínio fictício `acme.com` e faixas de endereço privadas.

<p align="center">
  <img src="screenshots/en/dashboard.png" width="900" alt="Visão geral do painel"><br>
  <sub><b>Painel</b> — tarefas ativas, achados confirmados, nós de ativos, gasto de tokens de LLM e o feed de atividade em uma só tela.</sub>
</p>

<p align="center">
  <img src="screenshots/en/findings.png" width="900" alt="Lista de achados"><br>
  <sub><b>Achados</b> — resultados agregados por gravidade, status, ativo e tarefa responsável, exportáveis para CSV.</sub><br>
  <sub>Os <b>títulos</b> dos achados são gerados pelo modelo, então termos técnicos em inglês podem aparecer, espelhando a aplicação alvo ([Escolha de modelo e idioma de saída](#escolha-de-modelo-e-idioma-de-saída)). A descrição sob cada título e o resto da interface ficam em inglês (o padrão; trocável em Configurações).</sub>
</p>

<p align="center">
  <img src="screenshots/en/chat.png" width="900" alt="Chat com humano no circuito"><br>
  <sub><b>Chat</b> — uma pessoa entra na execução autônoma para injetar dicas enquanto o agente resume a cadeia de ataque em inglês.</sub>
</p>

As telas originais (interface em chinês) estão disponíveis em [`README.zh.md`](README.zh.md#截图预览).

---

## Início rápido (Docker Compose)

> **Pré-requisitos:** Docker e Docker Compose. O banco de dados é o **PostgreSQL**, levantado pelo compose. A exploração exige uma **LLM** (`ANTHROPIC_API_KEY`, `OPENAI_API_KEY` ou `DEEPSEEK_API_KEY`; também pode ser definida na interface).

> **Imagem:** o serviço `artex` em `docker-compose.yml` baixa `ghcr.io/jiwoochris/artex-global`, a imagem desta edição global que este repositório publica no GitHub Container Registry a cada tag de release (`v*`). A tag padrão é `latest` (a release mais recente); defina `ARTEX_TAG` no `.env` para fixar uma release específica. A imagem original do upstream, `autumn27/artex`, foi retirada do Docker Hub e não é mais usada.

```bash
git clone https://github.com/jiwoochris/artex-global.git
cd artex-global
cp .env.example .env          # defina POSTGRES_PASSWORD; uma chave de LLM (ANTHROPIC/OPENAI/DEEPSEEK) é opcional, pode ser definida depois na interface
docker compose up -d          # levanta a imagem do artex + o postgres juntos
# → abra http://localhost:8787 (na primeira visita, defina a senha de admin em /setup)
#   /setup pede o token de setup impresso no log de inicialização: docker compose logs artex | grep -F '[auth]'
```

A imagem já traz ferramentas comuns (ripgrep, curl, vim, npm, nmap, entre outras), e quando levantada pelo compose, `./skills` e `./data` são montadas no host e sobrevivem à recriação do contêiner.

### Outros métodos de instalação

O upstream fornece vários métodos: um script de instalação (`./install.sh`), binários pré-compilados (Releases) e uma compilação de binário único a partir do código-fonte. Os comandos e o procedimento completo estão reunidos na seção "安装" (Instalação) de [`README.zh.md`](README.zh.md#安装) (em chinês); o essencial está reproduzido abaixo.

- **Script de instalação:** rodar `./install.sh` detecta/instala o Docker e deixa você escolher "① tudo em Docker" ou "② compilar e rodar localmente". "① tudo em Docker" baixa e inicia a mesma imagem do início rápido acima (`ghcr.io/jiwoochris/artex-global`), enquanto "② compilar e rodar localmente" compila você mesmo, do mesmo jeito que a **compilação de binário único a partir do código-fonte** abaixo.
- **Compilação de binário único a partir do código-fonte:**

  ```bash
  cd web && npm ci && npm run build:static && cd ..   # 1) build estático do frontend
  rm -rf server/webui/dist && mkdir -p server/webui/dist && cp -a web/out/. server/webui/dist/   # 2) sincroniza para o diretório embutido (evita aninhamento em novas compilações)
  CGO_ENABLED=0 go build -tags embedui -o artex ./cmd/artex   # 3) compila com o frontend embutido
  ./start.sh                                          # → http://localhost:8787
  ```

> O `npm ci` do passo 1) instala as devDependencies que a compilação precisa (por exemplo, `@tailwindcss/postcss`). Se o seu shell tiver `NODE_ENV=production` definido, o `npm ci` pula as devDependencies e a compilação falha com `Error: Cannot find module '@tailwindcss/postcss'`; nesse caso, instale com `npm ci --include=dev`.

> Inicie com `start.sh` (`start.bat` no Windows), e não rodando `./artex` diretamente. Esse script é um supervisor que reinicia o programa conforme o código de saída, e também cuida da atualização "em um clique" da interface.

---

## Configuração

**Banco de dados** (`config.json`, ou sobrescreva com a variável de ambiente `ARTEX_PG_DSN`):

```json
{
  "database": {
    "host": "127.0.0.1", "port": 5432,
    "user": "artex", "password": "suasenha",
    "dbname": "artex", "sslmode": "disable"
  }
}
```

**LLM:** `export ANTHROPIC_API_KEY=sk-...` (ou `OPENAI_API_KEY`, ou `DEEPSEEK_API_KEY`), ou informe na página "Configurações de LLM" da interface. Variáveis de ambiente opcionais: `ARTEX_LLM_PROVIDER` / `ARTEX_LLM_MODEL` / `ARTEX_LLM_BASE_URL` / `ARTEX_LLM_PROXY`. A DeepSeek fala o formato de conexão compatível com OpenAI por baixo, usa por padrão `https://api.deepseek.com/v1` e o modelo `deepseek-flash`, e os dois são substituíveis (por exemplo, se a DeepSeek renomear o modelo). Para apontar para qualquer outro endpoint compatível com OpenAI (um modelo nacional ou aberto, ou um proxy), defina `ARTEX_LLM_PROVIDER=openai` e `ARTEX_LLM_BASE_URL`.

**Idioma de saída:** esta edição força a saída voltada ao usuário para o idioma selecionado (inglês por padrão), por meio de uma pequena diretriz fixa no código, anexada ao prompt de sistema de cada papel (ela não traduz o corpo do raciocínio). Troque o idioma em Configurações, ou ajuste essa diretriz em `agent/prompt.go` (`langDirective`).

**Concorrência:** o número de agentes trabalhadores (workers) gerados por tarefa é ajustável em "Configurações do sistema" (padrão: 3).

**Flags comuns:** `./start.sh -addr :8787 -proxy :8788` — `-addr` é o frontend e a API, `-proxy` é a porta do proxy de gravação de tráfego. `-addr` tem como padrão `127.0.0.1:8787` (só conexões locais); passe um endereço de bind explícito, como `:8787`, para servir outras máquinas (veja "Proteção de primeira execução" abaixo).

### Escolha de modelo e idioma de saída

A imposição do idioma de saída é **conduzida por uma diretriz de prompt (`langDirective()` em `agent/prompt.go`), não por um limite fixo no código.** Por isso, o quanto a saída fica consistente no idioma selecionado depende da capacidade do modelo, do papel e do contexto. Os números de validação abaixo foram medidos com saída em coreano, enquanto o coreano era o padrão; a mesma tendência vale para os outros idiomas.

- **Use um modelo de ponta capaz.** Em uma execução curta de validação que aplicou só a diretriz de produção contra um sandbox local isolado, o modelo padrão `claude-opus-4-8` manteve a saída voltada ao usuário em coreano nos quatro papéis — planejador, trabalhador, relator e um pedido de planejamento em sandbox autorizado — sem nenhuma recusa. O `gpt-4o` também se manteve em coreano nos mesmos cenários. Um modelo menor e mais barato (por exemplo, `gpt-4o-mini`), em contraste, deixou o relatório recair para o idioma original. A qualidade do idioma de saída acompanha diretamente a capacidade do modelo, então use um modelo capaz sempre que uma pessoa for ler o relatório.
- **Alguma variação dependente de papel e contexto permanece.** A divergência aparece mais no papel e no formato de saída do que no idioma em si. Em particular, saídas curtas, como o resumo final de uma frase do trabalhador, podem expor o raciocínio em inglês do modelo ao pé da letra, e os campos estruturados de `report_finding` podem pender para o inglês, espelhando a aplicação alvo e seus termos técnicos. Em uma execução anterior, o resumo de situação do planejador do `gpt-4o` também voltou ao idioma original em alguns turnos. Declarar explicitamente "escreva no idioma selecionado" na instrução da tarefa aumenta a fidelidade.
- **Dê aos modelos de raciocínio um `max_tokens` generoso.** Um modelo de raciocínio que usa um canal de pensamento separado pode gastar inteiramente um orçamento pequeno de tokens de resposta em raciocínio interno e deixar a resposta final voltada ao usuário vazia. Aqui é a própria resposta que desaparece, não o idioma, então defina o `max_tokens` desse perfil de LLM alto o bastante.

> **Pegadinha do limite de tokens no caminho compatível com OpenAI.** Modelos da família OpenAI, como o `gpt-4o`, limitam os tokens de resposta a 16.384. Requisições compatíveis com OpenAI, porém, carregam um limite padrão de saída maior (32.768), então deixar isso sem alterar faz toda chamada falhar com `400 (max_tokens is too large)`. Nesse caso, **defina o `max_tokens` desse perfil para 16.384 ou menos na página de configurações de LLM.** Modelos da família Anthropic (incluindo o padrão `claude-opus-4-8`) permitem 32.768 e não caem nessa pegadinha.

### Proteção de primeira execução (token de setup e endereço de bind)

Existe uma única conta de administrador (`ARTEX`), cuja senha é criada na primeira visita a `/setup`. Para que quem chegar primeiro a uma instância ainda não inicializada não possa tomá-la, valem as proteções a seguir.

- **Token de setup.** Quando o servidor inicia sem senha, ele imprime uma linha `[auth] … Setup token: …` no console (`docker compose logs artex` no Docker). `/setup` e `POST /api/auth/init` (campo `setup_token`) só criam a senha quando esse valor confere, e tentativas erradas têm limite de taxa. Para implantações não assistidas, fixe-o com `ARTEX_SETUP_TOKEN`, ou defina a senha diretamente com `ARTEX_ADMIN_PASSWORD` (8 ou mais caracteres).
- **Faz bind em 127.0.0.1 por padrão.** Tanto o padrão `-addr` do `artex` quanto a publicação de porta em `docker-compose.yml` abrem só a interface de loopback. Para alcançar de outras máquinas, use `-addr :8787` ou `ARTEX_BIND=0.0.0.0` no `.env`, mas termine o setup inicial primeiro e prefira o layout de proxy reverso abaixo. Iniciar sem senha em um endereço que não seja loopback registra um aviso.
- **Trocar a senha encerra toda sessão.** A chave de assinatura dos tokens está vinculada ao hash da senha, então tokens emitidos antes de uma troca (pela interface, por `reset-password.sh` ou por uma edição direta no banco) param de funcionar em segundos. Ao recuperar uma conta comprometida, revise também as configurações de ferramentas personalizadas, MCP, LLM e notificações depois de trocar a senha.
- **CORS.** `/api` só responde a chamadas de navegador de origem cruzada vindas das origens listadas em `ARTEX_CORS_ORIGINS` (separadas por vírgula). A interface embutida é da mesma origem, então isso normalmente fica vazio; o padrão só permite o `next dev` de `dev.sh` (`http://localhost:5173`).

### Implantação com proxy reverso (HTTPS / expor só a 443)

O frontend e a API/SSE são servidos pela mesma porta do backend (padrão `:8787`), e o stream de atividade ao vivo conecta **na mesma origem** por padrão. Então não é preciso definir `NEXT_PUBLIC_SSE_BASE` separadamente: exponha só a 443 para a rede pública e mantenha a 8787 interna.

O SSE mantém uma conexão de vida longa e continua empurrando eventos, então você **precisa desativar o buffering** no proxy reverso. Se não desativar, o navegador conecta mas não recebe eventos (o stream de atividade parece travado carregando). Um exemplo de configuração do Nginx está em [`README.zh.md`](README.zh.md#反向代理部署https--只开放-443).

---

## Arquitetura do sistema

O ARTEX é um **sistema autônomo de teste de intrusão conduzido por múltiplos agentes de LLM.** Ele usa um único backend em Go (com o frontend em Next.js embutido) sobre o PostgreSQL, e as capacidades dos agentes vêm do SDK [`norma`](https://github.com/Autumn-27/norma). No centro está uma **estrutura de grafo duplo** e os dois mecanismos de autonomia ao redor dela: a troca de informação em nível de processo entre trabalhadores, e a lista de tarefas (todolist) compartilhada de múltiplas rodadas do planejador.

### Camadas gerais

```mermaid
flowchart TB
  subgraph FE["Frontend Next.js (embutido no binário único via go:embed)"]
    UI["Painel · Tarefas · Ativos · Grafo de cobertura · Tráfego · Workspace · Configurações do sistema"]
  end
  subgraph SRV["server (Go net/http)"]
    API["REST /api/*　autenticação JWT　SSE"]
    ENG["loop de agendamento do engine"]
    MGR["Manager　ciclo de vida de tarefa/engine/store"]
  end
  subgraph AG["agent (SDK norma)"]
    GO["goals　decomposição de objetivo + extração de escopo"]
    PL["planner　o único produtor de intenções"]
    WK["worker　executor ×N"]
    MA["mainagent　humano no circuito"]
  end
  subgraph DB["PostgreSQL"]
    AGRAPH["Grafo de ativos　assets / companies / task_scope"]
    EGRAPH["Grafo de exploração　exploration_nodes / anchors / activity"]
  end
  subgraph SUB["Subsistemas de apoio"]
    PROXY["proxy de gravação de tráfego　MITM + gravação com CA"]
    GUARD["guard / intercept　portão de aprovação de ferramenta"]
    ENR["enrich　enriquecimento assíncrono de DNS / HTTP"]
    EXT["MCP · skills · memória · relatório"]
  end

  UI -->|HTTP| API
  API --> MGR --> ENG
  ENG --> PL
  ENG --> WK
  API --> MA
  API --> GO
  PL --> DB
  WK --> DB
  MA --> DB
  GO --> DB
  WK -->|"grava o processo completo de Bash / HTTP"| PROXY
  WK --> GUARD
  WK --> ENR
  PL -.-> EXT
  WK -.-> EXT
  MA -.-> EXT
```

- **Frontend** — o build estático do Next.js é embutido no binário único com `go:embed`. Ele visualiza tarefas, ativos, cadeias de exploração e o grafo de cobertura, e fornece o chat com humano no circuito.
- **server** — cuida do roteamento `net/http`, da autenticação JWT e do SSE; o `Manager` é dono do ciclo de vida de tarefas, engines e do store do banco.
- **engine** — por tarefa, roda um `plannerLoop` e N goroutines de trabalhador, cuidando da atribuição de intenções, timeouts, pausa e drenagem.
- **agent** — dividido em goals / planner / worker / mainagent; o `ToolSet` expõe o grafo duplo como ferramentas de LLM.
- **db** — guarda o grafo duplo no PostgreSQL (pgx); o esquema embutido via `go:embed` cria as tabelas de forma idempotente a cada inicialização.
- **support** — o proxy MITM de gravação, o portão de aprovação, o enriquecimento assíncrono e o MCP / skills / memória / relatório.

### O grafo duplo: grafo de exploração + grafo de ativos

O sistema separa "o que é o alvo" de "o quanto já foi testado" em dois grafos independentes, mas ligados por âncoras.

- **Grafo de ativos (compartilhado globalmente)** — o armazém de ativos, fonte da verdade, compartilhado entre tarefas. Os nós são `root_domain / subdomain / ip / service / app / endpoint` e pertencem a uma empresa. As relações pai-filho (domínio → subdomínio → serviço → endpoint) e as chaves de deduplicação são todas calculadas pelo programa; os agentes só enviam a informação bruta.
- **Grafo de exploração (independente por tarefa)** — o "pensamento e progresso" de uma única tarefa. Os nós são `goal / intent / fact / finding / hint`, conectados por arestas como `spawns / derived_from / yields / proves`, formando cadeias de linhagem.
- **Os dois grafos são ligados por âncoras** — `exploration_anchors(node_id, asset_id)` fixa intenções, fatos e achados a ativos concretos. Isso permite consultar, do lado da exploração, qual ativo uma direção estava atacando, e, inversamente, qual intenção testou um dado ativo nesta tarefa e quais fatos produziu — nos dois sentidos.

```mermaid
flowchart LR
  subgraph EG["Grafo de exploração (por tarefa · cadeia de progresso)"]
    direction TB
    G["goal"]
    I1["intenção A"]
    F1["fato"]
    I2["intenção B"]
    FD["achado"]
    G -->|spawns| I1
    I1 -->|yields| F1
    F1 -->|derived_from| I2
    I2 -->|proves| FD
  end
  subgraph AG["Grafo de ativos (globalmente compartilhado · fonte da verdade)"]
    direction TB
    RD["root_domain"]
    SD["subdomain"]
    SV["service"]
    EP["endpoint"]
    RD --> SD --> SV --> EP
  end
  I1 -. âncora .-> SD
  F1 -. âncora .-> SV
  I2 -. âncora .-> EP
  FD -. âncora .-> EP
```

> Divisão de papéis: o **planejador** lê o estado do grafo de exploração e julga objetivos, emitindo **intenções** para a fronteira só quando há uma direção nova ainda não coberta. Um **trabalhador** pega **uma única intenção**, executa-a com ferramentas reais, grava os novos ativos/fatos/achados nos dois grafos e então para. O grafo de ativos é a verdade compartilhada; o grafo de exploração é a cadeia de progresso por tarefa.

### O engine e o ciclo de vida da intenção (um laço fechado de exploração)

O engine é um laço fechado **orientado a eventos**. Quando o grafo muda, ele acorda o planejador; quando o planejador emite uma intenção, um trabalhador a assume, a executa e grava os resultados; essa gravação, por sua vez, dispara a próxima rodada. Esse ciclo continua até que um objetivo seja provado (`prove_goal`).

```mermaid
sequenceDiagram
  autonumber
  participant EV as debounce de mudança no grafo
  participant P as planner
  participant FR as fila de intenções na fronteira
  participant W as worker
  participant PX as proxy de gravação
  participant DB as grafo duplo + atividade

  EV-->>P: acorda
  P->>DB: lê o estado (pré-busca do graph_overview + cobertura/escopo)
  P->>FR: atribui 0..N intenções (com asset_ids)
  Note over P,FR: na maioria das vezes atribui 0 — se não há direção nova, termina
  W->>FR: claimNext para receber uma intenção
  W->>DB: busca os ativos de origem (asset_ids) da intenção como informação inicial
  W->>PX: executa ferramentas reais (Kali / Bash / HTTP)
  PX-->>W: resposta (processo completo gravado + verificação de CA)
  W->>DB: grava fato / ativo / achado + atividade passo a passo
  DB-->>EV: grafo mudou
  EV-->>P: acorda de novo (laço fechado)
```

### Troca de informação em nível de processo entre trabalhadores

Em uma exploração profunda, observações valiosas (um erro específico, um fragmento de resposta, um parâmetro escondido) muitas vezes surgem durante o **processo de execução** de um trabalhador sem serem gravadas como um fato formal. Para evitar trabalho duplicado e deixar que trabalhadores posteriores construam sobre observações anteriores, os trabalhadores podem **pesquisar os processos de outros trabalhadores.**

- `search_all_worker_traces(q)` — pesquisa os processos de execução de outros trabalhadores na mesma tarefa por palavra-chave (os passos da intenção do próprio trabalhador são excluídos automaticamente). Os resultados carregam um `intent_id`.
- `list_worker_traces` / `get_worker_trace(intent_id, step_ids=[…])` — primeiro vê quais trabalhadores rodaram, depois puxa o conteúdo completo de passos específicos de um dado trabalhador para trocar detalhes.

Assim, mesmo quando ainda não existe um fato correspondente no grafo de exploração, um trabalhador posterior reaproveita observações do processo de outro. A informação flui entre trabalhadores no nível do "processo de execução", enquanto os limites permanecem intactos (cada trabalhador ainda executa só sua única intenção atribuída).

```mermaid
flowchart LR
  WA["worker A (intenção #12)"] -->|"atividade por passo"| ACT[("grafo de exploração · armazém de processo de atividade")]
  WB["worker B (intenção #34)"] -->|"atividade por passo"| ACT
  WC["worker C (intenção #56)"] ==>|"① search_all_worker_traces(q)"| ACT
  ACT ==>|"② resultados nos passos de A/B (o próprio excluído)"| WC
  WC ==>|"③ get_worker_trace(intent_id, step_ids)"| ACT
  ACT ==>|"④ retorna o conteúdo completo do processo"| WC
```

### A lista de tarefas compartilhada de múltiplas rodadas do planejador → uma cadeia de ataque estável

Uma cadeia de ataque real costuma ser uma sequência ordenada de passos mutuamente dependentes (por exemplo: achar um ponto de injeção → obter credenciais → movimento lateral → escalonamento de privilégio), e despachar tudo isso em paralelo de uma vez embaralharia a ordem. Por isso o planejador mantém uma **lista de planejamento que persiste por tarefa e é compartilhada entre os despertares.**

- O planejador é orientado a eventos, então acorda sempre que o grafo muda, mas **cada despertar é uma sessão nova.** A lista compartilhada registra a cadeia de ataque sequencial **uma vez** e então, nas rodadas seguintes, atribui intenções **um passo de cada vez, na ordem de dependência** (não desdobra a cadeia inteira antecipadamente em uma única rodada).
- A cada rodada, atribui uma intenção só ao próximo passo cujo pré-requisito está pronto e cujo fato do qual depende já existe, atualizando a lista conforme avança (marcando como completos os passos cujo fato já foi satisfeito).

```mermaid
flowchart TB
  subgraph TODO["lista compartilhada (persiste por tarefa · residente entre despertares)"]
    direction LR
    T1["1 ponto de injeção　[concluído]"]
    T2["2 obter credenciais　[em andamento]"]
    T3["3 movimento lateral　[aguardando pré-requisito]"]
    T4["4 escalonamento de privilégio　[aguardando pré-requisito]"]
    T1 -. pré-requisito satisfeito .-> T2 -.-> T3 -.-> T4
  end
  R1["despertar 1　despacha intenção ①"] --> T1
  R2["despertar 2 (① produz fato)　despacha intenção ②"] --> T2
  R3["despertar 3 (② produz fato)　despacha intenção ③"] --> T3
```

Isso deixa a cadeia de ataque avançar de forma confiável mesmo em um ambiente "orientado a eventos + sessão sem estado" — sem duplicação e sem sair de ordem. Este é o núcleo de como o ARTEX completa cadeias de ataque de múltiplos passos de forma autônoma.

---

## Material de defesa e detecção

Este repositório busca ajudar o **lado de quem defende** a entender como ataques autônomos de IA funcionam e a construir a capacidade de detectá-los e bloqueá-los. Ele pega o comportamento do ARTEX visto na arquitetura acima e o vira do avesso para uma **visão de quem defende**, mostrando o que observar e onde reforçar.

- **[Guia de Defesa e Detecção (docs/defense-en.md)](docs/defense-en.md)** (também em [coreano](docs/defense-ko.md))
  - Como os ataques autônomos de IA diferem dos scanners tradicionais, por que são difíceis de detectar e como detectá-los mesmo assim
  - As impressões digitais que quem defende pode observar (indicadores de comprometimento e assinaturas comportamentais) — separadas em visão do alvo e visão forense
  - Os pontos de entrada que atacantes miram e o hardening correspondente (autenticação auxiliar, IDOR, credential stuffing, sessões e segredos)
  - Regras de detecção para WAF/SIEM/log de autenticação (pseudorregras), um checklist de hardening e um resumo de resposta a incidentes
  - Canais oficiais coreanos para indicadores de comprometimento e alertas (KISA, FSI, PIPC) e os deveres de notificação previstos na lei coreana
- **[Regras de detecção prontas para implantar (detections/)](detections/)** — as detecções de impressão digital do guia, entregues como regras prontas para usar: a camada de host/log/SIEM como regras [Sigma](https://sigmahq.io) (atômicas + correlação; use `sigma convert` para Splunk, Elasticsearch e outros), e a camada de rede como regras [Suricata](https://suricata.io) voltadas aos User-Agents do prober de enriquecimento e do SDK norma.
  - **[Camada de cobertura do ATT&CK (detections/attack/)](detections/attack/)**: uma camada (JSON) do [MITRE ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/) que mapeia as regras acima para as técnicas que marcam, para você ver de relance qual comportamento de ataque cada regra pega. Toda técnica vem só das tags `attack.*` de uma regra, sem nada adicionado por suposição.
  - **[Lista de indicadores legível por máquina (detections/indicators/)](detections/indicators/)**: as impressões digitais únicas que o próprio ARTEX emite, reunidas em um único CSV (`artex_indicators.csv`) e também entregues como um evento MISP pronto para importar (`artex_indicators.misp.json`), para você colocar direto em uma tabela de consulta de SIEM ou em uma plataforma de inteligência de ameaças (MISP, ou qualquer coisa que importe o formato MISP) como indicadores de comprometimento (IoCs). Todo valor é uma string verificada no código-fonte do repositório, e cada linha carrega seu arquivo de origem e a regra de detecção.
  - **[Script de triagem de host (detections/triage/)](detections/triage/)**: um script somente leitura, [`artex_host_triage.py`](detections/triage/artex_host_triage.py), para quem responde a um incidente de pé no shell de um único host suspeito, sem SIEM nem sensor de rede. Ele confere as mesmas impressões digitais das regras acima, mais — no próprio host — os três indicadores de host/banco que a lista de indicadores propositalmente carrega sem uma regra Sigma, por não serem observáveis em log ou em rede (a porta de escuta do servidor, o endpoint do proxy de gravação, o esquema de exploração do PostgreSQL). Roda só com a biblioteca padrão, sem nada para instalar, e todo achado é uma pista de triagem que carrega a mesma ressalva da linha do indicador, nunca uma atribuição por si só.
  - As regras, a camada, os indicadores acima e o autoteste do script de triagem de host são todos rodados de novo e verificados pelos testes do repositório ([detections/tests/](detections/tests/)): uma regra de detecção que você não consegue rodar é só uma alegação.

> Este material é continuamente ampliado. Sugira regras de detecção ou itens de hardening adicionais como issues, e, ao enviar uma regra diretamente, siga o contrato da [seção "Contribuindo regras de detecção e testes de detecção" do guia de contribuição](CONTRIBUTING.en.md#contributing-detection-rules-and-detection-tests) (baseie todo indicador em fato observável, declare os limites, passe na validação estática e inclua um teste reproduzível).

---

## Desenvolvimento

Desenvolvimento e testes locais:

```bash
./dev.sh    # backend (:8787) + proxy de tráfego (:8788) + frontend next dev (:5173) → http://localhost:5173
```

- Backend: `go run ./cmd/artex` (sem `-tags embedui` o frontend não fica embutido)
- Frontend: `cd web && npm run dev` (faz proxy de `/api` para o backend, com hot reload)
- Testes: `go test ./...`
- Prévia mock (sem backend): `cd web && NEXT_PUBLIC_MOCK=1 npm run dev`

Para outros tópicos de desenvolvimento (como reverificação manual de vulnerabilidade), veja a seção "开发" (Desenvolvimento) de [`README.zh.md`](README.zh.md#开发).

As mudanças que esta edição global acrescenta sobre o ARTEX original (upstream) são registradas no [changelog (CHANGELOG.en.md)](CHANGELOG.en.md).

---

## Licença e isenção de responsabilidade

### Licença de código aberto

Este projeto é distribuído sob a **GNU Affero General Public License v3.0 (AGPL-3.0)**. Os termos completos estão no arquivo [LICENSE](LICENSE) na raiz do repositório.

Qualquer pessoa é livre para usar, modificar e distribuir, mas **obras derivadas também precisam ser publicadas sob a AGPL-3.0.** Em especial, se você modificar este projeto e **oferecê-lo a usuários pela rede (por exemplo, como um serviço online), precisa disponibilizar a esses usuários o código-fonte completo correspondente.** Esta edição global também mantém a AGPL-3.0.

> ⚠️ **Importante:** a licença de código aberto em si não restringe como o software pode ser usado. As "Restrições de uso" e o "Aviso de isenção de responsabilidade" abaixo são um compromisso adicional e um aviso sério que o autor original exige dos usuários — por favor, observe-os.

### Restrições de uso

- Use esta ferramenta para **ler e estudar o código-fonte**, e para **verificar seus princípios técnicos em um ambiente localmente isolado.**
- A menos que o alvo seja um que você possui ou para o qual tenha **autorização explícita e por escrito**, não varra, sonde, explore nem ataque nenhum site, serviço online ou sistema conectado.
- Usá-la para intrusão ilegal, roubo de dados, negação de serviço (DoS) ou qualquer outra atividade destrutiva ou criminosa é estritamente proibido.
- Você precisa cumprir todas as leis sobre segurança de rede, proteção de dados e crimes de informática do seu país e região (na Coreia, a 정보통신망법, a 개인정보보호법 e outras).

### Aviso de isenção de responsabilidade

Este projeto é fornecido "COMO ESTÁ", sem garantia expressa ou implícita de nenhum tipo. O autor original e os contribuidores não são responsáveis por nenhum dano direto ou indireto, perda de dados, dano a sistema ou disputa legal decorrente do uso desta ferramenta (independentemente de ter sido usada de forma apropriada ou não). **Baixar, instalar ou usar este projeto é considerado como tendo lido, entendido e concordado com todas as condições acima.**

**Toda a responsabilidade legal e as consequências recaem sobre o usuário.**

---

## Projeto original (upstream)

- Repositório original: [Autumn-27/ARTEX](https://github.com/Autumn-27/ARTEX) (hoje inacessível, conferido em 2026-10)
- README original (chinês): [README.zh.md](README.zh.md)
- Demonstração online original (interface em chinês): [https://artex-demo.vercel.app/](https://artex-demo.vercel.app/)
- SDK de agentes: [Autumn-27/norma](https://github.com/Autumn-27/norma)

---

## Nota sobre esta tradução

Esta tradução para português (Brasil) foi feita a partir do [`README.md`](README.md) em inglês em 27/11/2026, para o fork usado no laboratório de testes [`kit-tester`](https://github.com/cristianoliveira30/kit-tester). Nomes de arquivo, flags, variáveis de ambiente e identificadores de código permanecem no original; só o texto corrido e os rótulos dos diagramas foram traduzidos. Se o `README.md` em inglês mudar, esta tradução pode ficar desatualizada — em caso de dúvida, o inglês é a fonte de verdade.
