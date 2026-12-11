# Day Trade Analytics com Agentes de IA na AWS — do PC ao ar, explicado passo a passo

🧩 Projeto prático do **Módulo Especial de Consultoria na Área de Dados com Agentes de IA** (Data Science Academy). Uma app que analisa ações da Nasdaq em tempo real com **agentes de IA**, publicada numa máquina na AWS e aberta a qualquer navegador. Em ordem:

- **A app** — `dsa_app.py` em **Streamlit**, com um **time de agentes** (phidata) que usa o LLM do **Groq**: um agente financeiro (Yahoo Finance) e um de busca na web (DuckDuckGo), coordenados por um terceiro
- **A rede** — uma **VPC própria** (`dsa-vpc`), com subnet pública, tabela de rotas e Internet Gateway
- **A máquina** — uma **EC2** (`dsa-projeto-ai`, Amazon Linux 2023) acessada pelo **EC2 Instance Connect**, com **Miniconda** e Python 3.12
- **A publicação** — porta **8501** liberada no Security Group e a app rodando em segundo plano com **nohup**
- **As correções** — o que estava quebrado no material da aula em 12/2026 e como foi resolvido ([O que deu errado e como resolvi](#o-que-deu-errado-e-como-resolvi))

> ### ⭐ O resultado
> A app no ar pelo IP público da EC2, na porta 8501: digitando `MSFT` e clicando em **Analisar**, os agentes devolvem o resumo das recomendações dos analistas, as últimas notícias com as fontes e uma conclusão, seguidos de quatro gráficos (preço, candlestick, médias móveis e volume). → [Etapa 8](#etapa-8--liberar-a-porta-8501-e-testar)

A app é Python puro, mas o desafio é **colocá-la no ar**: criar a rede, a máquina, instalar o Python, levar os arquivos, abrir só as portas necessárias e mantê-la rodando depois que o terminal fecha. Este README explica **o que foi feito e por quê**, para um leigo acompanhar; os comandos ficam no guia (veja [Onde ver os comandos](#onde-ver-os-comandos)).

---

## Visão geral

![Arquitetura do Day Trade Analytics na AWS](arquitetura-linkedin.svg)

**Como ler o desenho, em linguagem simples** (os números seguem os fluxos do diagrama):

1. O **usuário** digita `http://<IP_PUBLICO>:8501` no navegador. O pedido entra na **VPC** pelo **Internet Gateway** (a tabela de rotas da subnet pública manda `0.0.0.0/0` para ele) e passa pelo **Security Group**, que só deixa entrar a porta 8501. Lá dentro, o **Streamlit** responde com a tela da app.
2. Ao clicar em **Analisar**, a app busca seis meses de preços no **Yahoo Finance** (biblioteca `yfinance`) e desenha os gráficos com **Plotly**.
3. Ao mesmo tempo, o **time de agentes** chama o LLM `openai/gpt-oss-120b` no **Groq**: o agente financeiro lê recomendações e fundamentos, o agente de busca procura notícias no **DuckDuckGo**, e o coordenador junta tudo numa resposta com fontes.
4. O **desenvolvedor** configura a máquina pelo **EC2 Instance Connect** (o terminal no navegador, porta 22) e deixa a app no ar com **nohup**. A chave do Groq fica no arquivo `.env`, fora do código.

> A imagem também está em [`arquitetura-linkedin.png`](arquitetura-linkedin.png), em alta resolução.

---

## A jornada, em ordem

Cada etapa segue o mesmo molde: **o que foi feito**, **o conceito** (com uma analogia do dia a dia), **por que assim**, a **validação** (o print que comprova a etapa, quando existe) e **onde estão os comandos**. As etapas são as fases do [`guia-aws.html`](guia-aws.html).

| # | Etapa | Conceito central | Validação |
|---|---|---|---|
| 0 | [Preparar os arquivos e a chave do Groq](#etapa-0--preparar-os-arquivos-e-a-chave-do-groq) | Chave de API, modelos aposentados | comandos do guia |
| 1 | [Conta e região](#etapa-1--conta-e-região) | Região | comandos do guia |
| 2 | [A rede: VPC própria](#etapa-2--a-rede-vpc-própria) | VPC, subnet pública, Internet Gateway | `VPC_dsa-vpc.png`, `Route_table_dsa-rtb-public.png`, `Subnet_IP_publico_automatico.png` |
| 3 | [A máquina: EC2](#etapa-3--a-máquina-ec2) | Servidor alugado, IP público | `EC2_dsa-projeto-ai.png`, `EC2_resumo_IPs.png` |
| 4 | [Conectar pelo EC2 Instance Connect](#etapa-4--conectar-pelo-ec2-instance-connect) | Terminal no navegador (SSH) | comandos do guia |
| 5 | [Python com o Miniconda](#etapa-5--python-com-o-miniconda) | Ambiente conda, versão do Python | comandos do guia |
| 6 | [Levar os arquivos da app](#etapa-6--levar-os-arquivos-da-app) | Editor vi, `.env` protegido | comandos do guia |
| 7 | [Rodar a app e o primeiro erro](#etapa-7--rodar-a-app-e-o-primeiro-erro) | pip, Streamlit, timeout | `Terminal_streamlit_run.png`, `Navegador_timeout_porta_8501.png` |
| 8 | [Liberar a porta 8501 e testar](#etapa-8--liberar-a-porta-8501-e-testar) | Regra de entrada no firewall | `Security_group_porta_8501.png`, `Navegador_app_tela_inicial.png`, `Navegador_app_analise_MSFT.png` |
| 9 | [Deixar no ar com nohup](#etapa-9--deixar-no-ar-com-nohup) | Processo em segundo plano | `Terminal_nohup.png` |
| 10 | [Encerrar e controlar custos](#etapa-10--encerrar-e-controlar-custos) | Terminate, o que cobra | comandos do guia |

---

### Etapa 0 — Preparar os arquivos e a chave do Groq

**O que foi feito.** Reuni no PC os três arquivos da app — `dsa_app.py` (a app), `requirements.txt` (as bibliotecas, com versão fixa) e `.env` (a chave do Groq) — e criei a chave de API no console do Groq. Antes de seguir, conferi se os modelos de IA usados no código ainda existiam: os dois tinham sido desligados.

**Conceito.**
- **Chave de API** é a "senha" que um programa usa para conversar com um serviço. Ela fica no `.env`, fora do código, para não vazar junto com ele. *Analogia:* a chave de casa fica no chaveiro, não colada na porta.
- **LLM** (modelo de linguagem) é o "cérebro" que os agentes consultam. O **Groq** hospeda vários e, de tempos em tempos, **aposenta** alguns.

**Por que assim.**
- **Modelos trocados:** `deepseek-r1-distill-llama-70b` e `llama-3.3-70b-versatile`, os da aula, saíram do ar. Sem a troca, a página abre, mas o **Analisar** falha. O substituto indicado pelo Groq para os dois é `openai/gpt-oss-120b`.
- **Arquivos corrigidos na raiz:** o `dsa_app.py` e o `requirements.txt` deste repositório já trazem as correções testadas (modelo `openai/gpt-oss-120b` e `yfinance 1.8.0`).
- **`.env` fora do Git:** o [`.gitignore`](.gitignore) impede que a chave suba para o GitHub.

📸 **Validação:** sem print — a chave aparece no console do Groq, e o teste no PC (opcional) abre a app em `localhost:8501`.

**Comandos:** `guia-aws.html`, Fase 0.

---

### Etapa 1 — Conta e região

**O que foi feito.** Entrei no Console da AWS e escolhi a região **us-east-2 (Ohio)**.

**Conceito.** A **região** é o lugar físico onde os recursos vão existir — um conjunto de data centers numa área do mundo. Cada região tem os seus próprios recursos: uma máquina criada em Ohio não aparece se o Console estiver em outra região. *Analogia:* as filiais de uma rede de lojas — o estoque de uma não aparece no sistema da outra.

**Por que assim.** Ohio é a região da aula. Conferir a região **antes** de criar qualquer coisa evita o susto clássico de "minha máquina sumiu", que quase sempre é só o Console aberto em outra região.

📸 **Validação:** sem print — o canto superior direito do Console mostra *United States (Ohio)* (visível nos prints das etapas seguintes).

**Comandos:** `guia-aws.html`, Fase 1.

---

### Etapa 2 — A rede: VPC própria

**O que foi feito.** Criei uma **VPC própria**, a `dsa-vpc` (faixa `10.0.0.0/16`), com o assistente "VPC and more": uma zona (us-east-2a), **uma subnet pública**, nenhuma privada, sem NAT Gateway, com a **tabela de rotas** `dsa-rtb-public` e o **Internet Gateway**. Depois liguei o "IP público automático" na subnet.

**Conceito.**

| Peça | O que é / para que serve | Analogia |
|---|---|---|
| **VPC** | Uma rede particular e isolada dentro da AWS. Toda máquina vive dentro de uma. | Um condomínio fechado |
| **Subnet** | Um pedaço da VPC, preso a uma zona. | Uma rua do condomínio |
| **Subnet pública** | Tem rota para a internet (`0.0.0.0/0 → Internet Gateway`). | Rua com saída para a avenida |
| **Internet Gateway** | A ligação da VPC com a internet. | O portão do condomínio |
| **Tabela de rotas** | A lista de "para chegar em X, vá por Y". É ela que torna a subnet pública. | As placas de trânsito |
| **IP público automático** | Dá a cada máquina nova um endereço alcançável pela internet. | O número na fachada da casa |

**Por que assim.**
- **VPC própria em vez da padrão (diferente da aula):** para ver e entender cada peça da rede e poder apagar tudo no fim sem tocar no que a conta já tinha. Usar a VPC default também funciona — o guia mostra as duas opções.
- **Uma subnet pública só:** a app precisa ser alcançada pela internet e não há banco de dados para esconder. Subnet privada e NAT Gateway (que cobra por hora) não teriam uso.
- **IP público automático:** sem ele, a EC2 nasce sem endereço público e o navegador não tem como chegar nela.
- **A rede primeiro:** a máquina é criada **dentro** da VPC, e isso não se troca depois.

📸 **Validação** — `dsa-vpc` disponível, ao lado da VPC padrão da conta:

![VPC dsa-vpc](readme_imagens/VPC_dsa-vpc.png)

📸 **Validação** — a tabela de rotas `dsa-rtb-public`, associada à subnet pública:

![Tabela de rotas dsa-rtb-public](readme_imagens/Route_table_dsa-rtb-public.png)

📸 **Validação** — IP público automático ligado na `dsa-subnet-public1-us-east-2a`:

![Subnet com IP público automático](readme_imagens/Subnet_IP_publico_automatico.png)

**Comandos:** `guia-aws.html`, Fase 2.

---

### Etapa 3 — A máquina: EC2

**O que foi feito.** Lancei a EC2 **`dsa-projeto-ai`** com **Amazon Linux 2023**, tipo **t3.micro**, na `dsa-vpc` e na subnet pública, com o Security Group `launch-wizard-1` (portas 22 e 80, criadas pelo assistente).

**Conceito.**
- **EC2** é um servidor virtual alugado por hora na AWS.
- **Tipo de instância** (`t3.micro`) é o "tamanho" da máquina: quantos processadores e quanta memória. A micro tem 1 GB de RAM — suficiente para esta app.
- **IP público × IP privado:** o privado (`10.0.x.x`) só vale dentro da VPC; o público é o endereço pelo qual a internet chega à máquina. *Analogia:* o ramal interno de uma empresa × o número de telefone externo.

**Por que assim.**
- **t3.micro em vez de t2.micro:** a aula usa a t2, mas o tipo gratuito varia de conta para conta (o guia trata disso). Esta máquina foi criada como t3.micro; para a app, as duas servem.
- **Amazon Linux 2023:** o sistema da aula, mantido pela AWS e leve.
- **O IP público muda** se a máquina for parada e ligada de novo — por isso o endereço da app é sempre conferido no Console antes de abrir.

📸 **Validação** — `dsa-projeto-ai` em execução, t3.micro, na zona us-east-2a:

![EC2 dsa-projeto-ai](readme_imagens/EC2_dsa-projeto-ai.png)

📸 **Validação** — o resumo da instância: IP privado `10.0.6.47`, dentro da `dsa-vpc`, e o IP público atribuído (coberto no print):

![Resumo da EC2 com os IPs](readme_imagens/EC2_resumo_IPs.png)

**Comandos:** `guia-aws.html`, Fase 3.

---

### Etapa 4 — Conectar pelo EC2 Instance Connect

**O que foi feito.** Abri o terminal da máquina direto no navegador, pelo botão **Connect** › **EC2 Instance Connect**, com o usuário `ec2-user`.

**Conceito.** O **EC2 Instance Connect** abre uma sessão **SSH** (o acesso remoto tradicional a servidores Linux, pela porta 22) sem precisar baixar o arquivo de chave no PC: a AWS gera uma chave temporária a cada conexão. *Analogia:* em vez de carregar a chave do prédio, o porteiro libera a entrada na hora, depois de conferir quem você é.

**Por que assim.** É o caminho mais simples para quem nunca usou SSH, e é o que a aula mostra. Ele exige a **porta 22 aberta** no Security Group — por isso a regra criada na Etapa 3.

📸 **Validação:** sem print próprio — o terminal aberto aparece nos prints das Etapas 7 e 9, com o prompt `[ec2-user@ip-10-0-6-47 ~]$`.

**Comandos:** `guia-aws.html`, Fase 4.

---

### Etapa 5 — Python com o Miniconda

**O que foi feito.** Baixei e instalei o **Miniconda** na EC2. Como ele trouxe um Python mais novo que o 3.12, criei o ambiente **`dsa`** com Python 3.12 e passei a trabalhar nele (o prompt mostra `(dsa)`).

**Conceito.**
- **Miniconda** é a versão mínima do Anaconda: o Python e o gerenciador `conda`, sem os pacotes extras que não caberiam bem numa máquina pequena.
- **Ambiente conda** é uma "caixa" com uma versão de Python e suas bibliotecas, separada das outras. *Analogia:* uma estante só para os livros de um projeto, sem misturar com os de casa.

**Por que assim.** O Miniconda "latest" muda com o tempo. As bibliotecas do projeto têm **versão fixa** e não trazem pacote pronto para um Python tão novo, então a instalação falhava (veja [O que deu errado](#o-que-deu-errado-e-como-resolvi)). Com o ambiente em 3.12, todas instalam sem compilar nada. A cada nova conexão, é preciso rodar `conda activate dsa`.

📸 **Validação:** sem print próprio — `python --version` responde `Python 3.12.x`, e o prompt `(dsa)` aparece nos prints das Etapas 7 e 9.

**Comandos:** `guia-aws.html`, Fase 5.

---

### Etapa 6 — Levar os arquivos da app

**O que foi feito.** Criei a pasta `~/app` e, dentro dela, os três arquivos com o editor **vi**, colando o conteúdo copiado do PC. Protegi a chave com `chmod 600 .env` e conferi o código com `py_compile`.

**Conceito.**
- **vi** é o editor de texto que vem em todo Linux. Ele tem "modos": no normal, as teclas são comandos; no de inserção (`i`), viram texto.
- **`chmod 600`** deixa só o dono ler e gravar o arquivo — a chave do Groq fica invisível para outros usuários da máquina.

**Por que assim.** Copiar e colar no vi dispensa transferir arquivos pela rede, o que é mais simples para quem está começando. O cuidado é **colar uma vez só**: se o vi abrir um arquivo que já tem texto, é preciso apagar tudo antes (`:%d`), senão o código fica duplicado — e o `py_compile` não percebe, porque o arquivo dobrado continua sendo Python válido.

📸 **Validação:** sem print próprio — o `ls -la` no print da Etapa 9 mostra os arquivos na pasta, com o `.env` em `-rw-------`.

**Comandos:** `guia-aws.html`, Fase 6.

---

### Etapa 7 — Rodar a app e o primeiro erro

**O que foi feito.** Instalei as bibliotecas com `pip install -r requirements.txt`, confirmei o `yfinance` atualizado e iniciei a app com `streamlit run dsa_app.py`. O terminal mostrou os endereços da app, mas o navegador **não abriu**: deu `ERR_CONNECTION_TIMED_OUT`.

**Conceito.**
- **pip** é o instalador de bibliotecas Python; o `requirements.txt` é a lista que ele segue.
- **Streamlit** transforma um script Python numa página web, servida na porta **8501**.
- **Timeout** é esperar sem resposta: o pedido saiu do navegador, mas algo no caminho o descartou em silêncio.

**Por que assim.** O erro é **esperado** e didático: a app estava rodando (o terminal provava), mas o **Security Group** só tinha as portas 22 e 80. O firewall descarta tudo que não tem regra, então o navegador espera até desistir. Separar "app parada" de "porta fechada" é a lição desta etapa.

📸 **Validação** — Streamlit no ar dentro da EC2, no ambiente `(dsa)`:

![streamlit run no terminal](readme_imagens/Terminal_streamlit_run.png)

📸 **Validação** — o navegador sem resposta: a porta 8501 ainda está fechada:

![Timeout na porta 8501](readme_imagens/Navegador_timeout_porta_8501.png)

**Comandos:** `guia-aws.html`, Fase 7.

---

### Etapa 8 — Liberar a porta 8501 e testar

**O que foi feito.** Adicionei ao Security Group `launch-wizard-1` uma regra de entrada **Custom TCP, porta 8501**. Sem reiniciar nada, recarreguei a página: a app abriu. Digitei `MSFT`, cliquei em **Analisar** e os agentes responderam, com os quatro gráficos.

**Conceito.** O **Security Group** é o firewall da EC2: uma lista de "quem pode entrar e por qual porta". A regra vale **na hora**, sem reiniciar a máquina nem a app. *Analogia:* a portaria do prédio — basta incluir o nome na lista para a visita subir.

**Por que assim.**
- **Só a porta necessária:** 22 para o terminal, 8501 para a app (a 80 veio do assistente e não é usada).
- **O teste de ponta a ponta:** a página abrir prova a **rede**; o **Analisar** funcionar prova a **chave do Groq**, os **modelos** trocados e o **Yahoo Finance** respondendo.

📸 **Validação** — as regras de entrada, com a 8501 (Custom TCP) adicionada:

![Security Group com a porta 8501](readme_imagens/Security_group_porta_8501.png)

📸 **Validação** — a app aberta pelo IP público da EC2:

![App na tela inicial](readme_imagens/Navegador_app_tela_inicial.png)

📸 **Validação** — a análise de `MSFT`: recomendações dos analistas, notícias com fontes, conclusão e os gráficos de preço, candlestick, médias móveis e volume:

![Análise de MSFT gerada pelos agentes](readme_imagens/Navegador_app_analise_MSFT.png)

**Comandos:** `guia-aws.html`, Fase 8.

---

### Etapa 9 — Deixar no ar com nohup

**O que foi feito.** Parei a app (Ctrl + C) e iniciei de novo em segundo plano: `nohup streamlit run dsa_app.py --server.port=8501 --server.address=0.0.0.0 &`. Fechei o terminal e a app continuou respondendo no navegador.

**Conceito.**
- **`nohup`** ("no hang up") faz o programa ignorar o fechamento do terminal; as mensagens vão para o arquivo `nohup.out`.
- **`&`** devolve o prompt na hora, com o programa rodando em segundo plano.
- **`--server.address=0.0.0.0`** faz a app aceitar conexões de fora da máquina.

*Analogia:* deixar a loja aberta com um funcionário lá dentro, em vez de fechar as portas quando o dono vai embora.

**Por que assim.** Sem o `nohup`, a app morre junto com a sessão do terminal. Em segundo plano, o Ctrl + C não a alcança mais: para parar, usa-se `pkill -f "streamlit run"`, e para ver as mensagens, `tail -f ~/app/nohup.out`.

📸 **Validação** — a app iniciada com `nohup`, o `nohup.out` criado e os arquivos na pasta (`.env` só com permissão do dono):

![nohup no terminal](readme_imagens/Terminal_nohup.png)

**Comandos:** `guia-aws.html`, Fase 9.

---

### Etapa 10 — Encerrar e controlar custos

**O que fazer.** Ao terminar os testes, encerrar a máquina com **Terminate** e, por fim, apagar a `dsa-vpc`.

**Conceito.**

| Cobra enquanto existe | Não cobra |
|---|---|
| A EC2 ligada (fora da camada gratuita), o disco e o **IPv4 público** | VPC, subnet, tabela de rotas, Internet Gateway e Security Group |

- **Stop** desliga, mas o disco continua cobrando e o IP público muda ao religar. **Terminate** apaga a máquina de vez.

**Por que assim.** A AWS cobra pelo IPv4 público enquanto a máquina existe, mesmo com a camada gratuita. Apagar tudo no fim evita surpresa na fatura. A VPC só pode ser apagada depois da máquina ("primeiro quem usa, depois quem é usado"). **A VPC default nunca deve ser apagada.**

📸 **Validação:** sem print — depois do Terminate, a lista de instâncias fica vazia (ou com a máquina em *Terminated*).

**Comandos:** `guia-aws.html`, Fase 10.

---

## O que deu errado e como resolvi

O material da aula é de 2025; em 12/2026, quatro coisas tinham mudado. Todas as correções já estão no guia e nos arquivos deste repositório.

| Sintoma | Causa | Solução |
|---|---|---|
| `Failed to build 'lxml'` / `libxml2 and libxslt development packages` no `pip install` | O Miniconda trouxe um Python mais novo que o 3.12; as versões fixas das bibliotecas não têm pacote pronto para ele | Ambiente conda com Python 3.12: `conda create -n dsa ... python=3.12` e `conda activate dsa` (Etapa 5) |
| `set_page_config() can only be called once` no navegador | O código foi colado **duas vezes** no vi (o arquivo tinha o dobro das linhas) | Abrir o arquivo, apagar tudo com `:%d`, colar uma vez só e conferir com `grep -c set_page_config` (Etapa 6) |
| **Analisar** falhando com os modelos da aula | O Groq desligou `deepseek-r1-distill-llama-70b` e `llama-3.3-70b-versatile` | Trocar pelo `openai/gpt-oss-120b`, o substituto indicado pelo Groq (Etapa 0) |
| `YFRateLimitError: Too Many Requests` | O Yahoo Finance bloqueia o `yfinance 0.2.54` da aula | Atualizar para o `yfinance 1.8.0`, que traz o `curl_cffi` e conversa com o Yahoo como um navegador (Etapa 7) |

---

## Glossário

| Termo | Em uma linha |
|---|---|
| **Agente de IA** | Programa que usa um LLM para decidir e agir, chamando ferramentas (busca, dados financeiros). |
| **Chave de API** | Senha que um programa usa para acessar um serviço (aqui, o Groq). |
| **chmod 600** | Permissão que deixa só o dono ler e gravar um arquivo. |
| **CIDR (10.0.0.0/16)** | Forma de escrever uma faixa de endereços IP. |
| **conda / ambiente conda** | Gerenciador do Miniconda; o ambiente é uma "caixa" com uma versão de Python e suas bibliotecas. |
| **DuckDuckGo** | Buscador usado pelo agente de busca para achar notícias. |
| **EC2** | Servidor virtual alugado por hora na AWS. |
| **EC2 Instance Connect** | Terminal SSH aberto pelo navegador, com chave temporária. |
| **`.env`** | Arquivo com segredos (a chave do Groq), fora do código e fora do Git. |
| **Groq** | Serviço que hospeda LLMs e responde muito rápido; os agentes o chamam pela API. |
| **IP público / privado** | O endereço alcançável pela internet / o que só vale dentro da VPC. |
| **Internet Gateway** | Ligação entre a VPC e a internet. |
| **LLM** | Modelo de linguagem: o "cérebro" que escreve as respostas dos agentes. |
| **Miniconda** | Versão mínima do Anaconda: Python mais o gerenciador `conda`. |
| **nohup** | Mantém um programa rodando depois que o terminal fecha. |
| **phidata** | Biblioteca Python usada para montar os agentes e o time de agentes. |
| **pip** | Instalador de bibliotecas Python. |
| **Plotly** | Biblioteca de gráficos interativos. |
| **Porta** | O "número da sala" de um programa na máquina (22 = SSH, 8501 = Streamlit). |
| **Região / Zona (AZ)** | Região é a localização (us-east-2, Ohio); zona é um data center separado dentro dela. |
| **requirements.txt** | A lista de bibliotecas, com versão fixa, que o pip instala. |
| **Security Group** | Firewall da EC2: define portas e origens permitidas. |
| **SSH** | Acesso remoto tradicional a servidores Linux, pela porta 22. |
| **Streamlit** | Biblioteca que transforma um script Python numa página web. |
| **Subnet pública** | Pedaço da VPC com rota para a internet. |
| **Tabela de rotas** | A lista de "para chegar em X, vá por Y" de uma subnet. |
| **Terminate** | Apagar de vez uma EC2 (diferente de Stop, que só desliga). |
| **Ticker** | O código de uma ação na bolsa (ex.: `MSFT`, Microsoft). |
| **Timeout** | Espera sem resposta; aqui, sinal de porta fechada no firewall. |
| **vi** | Editor de texto do terminal Linux. |
| **VPC** | Rede particular e isolada dentro da AWS. |
| **yfinance** | Biblioteca que busca cotações e dados de empresas no Yahoo Finance. |

---

## Onde ver os comandos

| Material | Conteúdo |
|---|---|
| [`guia-aws.html`](guia-aws.html) | **Guia passo a passo**: Console da AWS + terminal, fase a fase (Fases 0 a 10), com comandos para copiar, respostas esperadas, diagramas com ícones da AWS, checklist, resumo de cada fase e o anexo "Quando der errado". As Etapas deste README indicam a fase correspondente. |
| [`dsa_app.py`](dsa_app.py) | A app (Streamlit + agentes), já com o modelo `openai/gpt-oss-120b`. |
| [`requirements.txt`](requirements.txt) | As bibliotecas com versão fixa, já com o `yfinance 1.8.0`. |
| [`LEIAME.txt`](LEIAME.txt) | O roteiro original da aula (execução local e na AWS). |
| [`arquitetura-linkedin.svg`](arquitetura-linkedin.svg) · [`.png`](arquitetura-linkedin.png) | O desenho da arquitetura, com ícones oficiais da AWS. |

> O guia em HTML é um arquivo para abrir no navegador (baixe o arquivo ou clone o repositório).
>
> **A chave do Groq não está no repositório.** Para rodar, crie um `.env` com `GROQ_API_KEY=<SUA_CHAVE>` na mesma pasta do `dsa_app.py`.
>
> **Sobre os prints:** as imagens em `readme_imagens/` tiveram os dados da conta cobertos com tarja preta (nome e ID da conta, IDs de recursos, ARNs, IP público e DNS público). O IP privado (`10.0.6.47`) aparece porque só vale dentro da VPC. Nos textos, valores pessoais aparecem como marcadores, por exemplo `<IP_PUBLICO>`.
