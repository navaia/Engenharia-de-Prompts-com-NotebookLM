# 🌐 Caderno Temático: Redes Avançadas — MPLS, BGP e Segurança de Infraestrutura ISP

> **Desafio de Projeto — DIO | Engenharia de Prompts com NotebookLM**

---

## 📌 Contexto e Objetivos

### Assunto de Interesse
Este caderno temático foi construído com foco em **redes de telecomunicações de nível ISP/carrier**, abrangendo os três pilares que sustentam a internet moderna:

1. **MPLS (Multi-Protocol Label Switching)** — a tecnologia de encaminhamento "camada 2.5" que viabiliza VPNs, Engenharia de Tráfego e backbone unificado.
2. **BGP (Border Gateway Protocol)** — o protocolo de roteamento entre sistemas autônomos, responsável por governar o tráfego global da internet.
3. **Segurança de Infraestrutura** — hardening de roteadores concentradores PPPoE, mitigação de DDoS, controle de botnets e sanitização de ataques.

### Objetivos de Estudo

- Compreender a arquitetura e o funcionamento do MPLS, incluindo LSP, FEC, LDP e PHP.
- Dominar os fundamentos do BGP, suas políticas de roteamento, atributos e mecanismos de segurança (RPKI, MD5, RTBH).
- Aprender a configurar sessões BGP em ambientes Cisco com boas práticas de segurança.
- Desenvolver estratégias de proteção para roteadores concentradores PPPoE contra ataques de botnets, DDoS e exploração de portas.
- Construir um repertório de prompts reutilizáveis para revisão e aprofundamento futuro nos temas.

---

## 📚 Curadoria de Fontes

> ⚠️ **Nota:** As 3 fontes abaixo representam uma seleção das **48 fontes** utilizadas no NotebookLM para a composição deste caderno temático.

| # | Título | Descrição | Link |
|---|--------|-----------|------|
| 1 | **BGP Design and Implementation (2013)** | Livro técnico completo sobre arquitetura BGP, políticas de roteamento, segurança e implementação em ambientes reais de ISP. | [📄 Acessar PDF](https://elhacker.info/manuales/Redes/Cisco/Routing/BGP/BGP%20Design%20and%20Implementation%202013.pdf) |
| 2 | **Advanced Programming in the UNIX Environment** | Obra de referência sobre programação de sistemas UNIX, essencial para entender o comportamento do sistema operacional subjacente a equipamentos de rede e servidores. | [📄 Acessar PDF](https://cdn.bookey.app/files/pdf/book/en/advanced-programming-in-the-unix-environment.pdf) |
| 3 | **Fonte Técnica Complementar (Caibitim)** | Material técnico adicional sobre redes e infraestrutura utilizado como referência no caderno. | [📄 Acessar PDF](https://book.caibitim.duckdns.org/download/44/pdf/44.pdf) |

Foram utilizadas 48 fontes no NotebookLM, diversos livros sobre cibersegurança, tcp/ip, etc.
---

## 🔬 Engenharia de Prompts e Cicatrizes

Esta seção documenta os prompts estratégicos elaborados, as variações testadas, as respostas obtidas e as dificuldades encontradas no processo.

---

### Prompt 1 — Fundamentos do MPLS

**🎯 Prompt utilizado:**
```
Converse sobre o que essas fontes dizem de MPLS Fundamentals.
```

**📝 Estratégia por trás do prompt:**
Prompt aberto e exploratório, usado para mapear o território do tema e identificar quais conceitos as fontes cobrem. A palavra "converse" foi intencional para estimular uma resposta dialogada e não apenas uma listagem seca.

**✅ Resultado obtido (resumo):**
O NotebookLM identificou e estruturou os seguintes núcleos temáticos com base nas fontes:
- **Arquitetura:** LER (Label Edge Router) e LSR (Label Switch Router); conceitos de PE e P em VPNs.
- **Rótulo MPLS:** campo de 32 bits com subcampos Label Value (20 bits), EXP/TC (3 bits), BoS (1 bit) e TTL (8 bits).
- **Operações:** Push, Swap e Pop.
- **Protocolos de sinalização:** LDP, RSVP-TE e MP-BGP.
- **Benefícios reais:** Core livre de BGP, Engenharia de Tráfego (TE) e infraestrutura unificada (AToM).
- **PHP (Penultimate Hop Popping):** otimização de encaminhamento no penúltimo salto.

**⚠️ Cicatriz (dificuldade encontrada):**
A resposta inicial misturou conceitos de plano de controle e plano de dados sem distinção clara. Foi necessário fazer um prompt de refinamento pedindo separação por "função de cada componente" para obter clareza didática.

---

### Prompt 2 — BGP, Segurança e DDoS

**🎯 Prompt utilizado:**
```
Converse sobre o que essas fontes dizem sobre bgp, segurança e controle de rotas,
reconhecendo ataques ddos e sanitizando
```

**📝 Estratégia por trás do prompt:**
Prompt composto, combinando três subtemas em uma única consulta para testar a capacidade de síntese do NotebookLM. A palavra "sanitizando" foi proposital — um teste para verificar se a IA reconheceria o termo técnico de segurança (sanitização de mídia/tráfego).

**✅ Resultado obtido (resumo):**
- **Segurança de sessão BGP:** Autenticação MD5, GTSM, RPKI para prevenção de prefix hijacking, proteção contra TCP Reset.
- **Controle de rotas:** prefix-lists, ACLs, route-maps, Comunidades BGP, ORF e BGP Flowspec.
- **Reconhecimento de DDoS:** Monitoramento via NetFlow, IDS/IPS, análise de baseline com SIEM/NIDS.
- **Mitigação:** RTBH (Remote Triggered Black-Hole), Sinkholing, Egress Filtering.
- **Sanitização de mídia (NIST SP 800-88):** Três níveis — Clear, Purge e Destroy.

**⚠️ Cicatriz (dificuldade encontrada):**
O NotebookLM interpretou "sanitizando" no contexto de limpeza de mídias físicas (NIST SP 800-88), quando a intenção era também cobrir sanitização de tráfego de rede. O prompt foi ambíguo. **Lição aprendida:** Termos com duplo sentido técnico exigem contextualização explícita no prompt.

---

### Prompt 3 — Configuração BGP Prática em Cisco

**🎯 Prompt utilizado:**
```
explique como subo uma sessão bgp em um roteador cisco com endereços e senhas fictícias
```

**📝 Estratégia por trás do prompt:**
Prompt orientado à prática. A solicitação de "endereços e senhas fictícias" foi uma técnica deliberada para obter um exemplo concreto e aplicável sem expor informações reais, ao mesmo tempo que ancora a resposta em um cenário realista.

**✅ Resultado obtido (resumo):**
O NotebookLM gerou um guia passo a passo modular:

```
1. router bgp 65001
2. bgp router-id 1.1.1.1
3. neighbor 192.168.10.2 remote-as 65002
4. neighbor 192.168.10.2 password MinhaSenhaSegura123
5. neighbor 192.168.10.2 update-source Loopback0
6. address-family ipv4 unicast
   neighbor 192.168.10.2 activate
7. Verificação: show ip bgp summary  → Estado: Established
```

**⚠️ Cicatriz (dificuldade encontrada):**
A resposta omitiu os comandos dentro do bloco `address-family` no corpo principal (mostrou apenas como texto descritivo). Foi necessário um prompt de follow-up pedindo explicitamente os comandos completos formatados como bloco de código para obter o output utilizável diretamente.

---

### Prompt 4 — Segurança Completa em Concentrador PPPoE

**🎯 Prompt utilizado:**
```
como eu faço a segurança completa em um roteador concentrador pppoe para os clientes
não serem afetados por ataques de bots que ocorrem todos os dias, tentando achar brechas
para "danificar" equipamentos e roubar dados
```

**📝 Estratégia por trás do prompt:**
Prompt com contexto de cenário real ("todos os dias"), o que estimulou a IA a priorizar medidas operacionais e práticas em vez de teóricas. O uso de aspas em "danificar" foi um sinal semântico para incluir tanto ataques de disponibilidade quanto de integridade.

**✅ Resultado obtido (resumo):**
Quatro camadas de defesa documentadas:
1. **Autenticação:** CHAP/MS-CHAPv2 (nunca PAP), servidor RADIUS centralizado (AAA).
2. **Isolamento:** VLANs e VRFs por cliente para impedir movimento lateral de bots.
3. **Anti-DDoS:** SYN Cookies, Rate Limiting por IP, detecção de Beaconing C&C, RTBH/Sinkholing.
4. **Hardening:** Desabilitar Telnet (usar SSH/HTTPS), ACLs em interfaces de gerência, uRPF, desativar serviços desnecessários, atualização de firmware.
5. **Monitoramento:** SIEM com baseline de tráfego para detecção de anomalias.

**⚠️ Cicatriz (dificuldade encontrada):**
A resposta foi abrangente demais para uso operacional imediato. Faltou uma tabela de ações priorizadas por criticidade. **Solução:** Prompts subsequentes com escopo reduzido (veja Prompt 5).

---

### Prompt 5 — Portas Perigosas e Mitigação de Flood

**🎯 Prompt utilizado:**
```
como eu faço a segurança completa em um roteador concentrador pppoe para os clientes:
* liste portas que preciso fazer o bloqueio de serviços que os clientes não utilizam,
  mas são perigosas se não houver um filtro
* filtro de quais portas para mitigar packet flood em um cliente, mas que continue
  sendo responsivo em caso de testes normais (ex: ping)
```

**📝 Estratégia por trás do prompt:**
Refinamento do Prompt 4 com uso de **lista estruturada com marcadores** para forçar uma resposta também estruturada. A restrição explícita de manter o ping funcional demonstrou domínio de contexto operacional real — técnica avançada de prompt engineering.

**✅ Resultado obtido:**

**Portas para bloqueio em direção ao cliente (deny by default):**

| Porta | Protocolo | Serviço | Risco |
|-------|-----------|---------|-------|
| TCP 23 | Telnet | Acesso remoto sem criptografia | Crítico |
| TCP 21 / UDP 69 | FTP / TFTP | Transferência de arquivos sem criptografia | Alto |
| TCP/UDP 135–139, 445 | NetBIOS / SMB | Exploração Windows, ransomware | Crítico |
| TCP 3389 | RDP | Brute-force e invasão remota Windows | Alto |
| TCP/UDP 161–162 | SNMP | Coleta de dados da rede por bots | Alto |
| TCP 1433 / 1521 | MS-SQL / Oracle | Bancos de dados expostos | Crítico |
| TCP/UDP 7 / 19 | Echo / Chargen | Ataques de amplificação (Fraggle) | Médio |

**Mitigação de Flood preservando responsividade:**
- **ICMP Rate Limiting** (não bloqueio total — permite diagnósticos normais).
- **SYN Cookies** para proteção contra SYN Flood.
- **Flood Guard** em switches de agregação (limite de MACs por porta).
- **uRPF** para descartar pacotes com IP de origem spoofado.
- **Bloqueio de Directed Broadcasts** para prevenir Smurf attacks.

**⚠️ Cicatriz (dificuldade encontrada):**
A IA não gerou automaticamente a tabela de portas formatada — entregou como lista corrida. A formatação em tabela foi aplicada manualmente durante a curadoria desta documentação. **Lição:** Para outputs tabulares, incluir no prompt: *"organize em formato de tabela com colunas: porta, protocolo, serviço, risco"*.

---

## 📖 Miniguia de Estudo — Resultado Final Consolidado

---

###Resumos Estruturados

#### 1. MPLS — Multi-Protocol Label Switching

**O que é:** Tecnologia de "camada 2.5" que separa a decisão de encaminhamento do processamento de cabeçalho IP, usando rótulos de comprimento fixo para comutação rápida.

**Componentes principais:**
- **LER (Label Edge Router):** Borda da rede. Insere (push) ou remove (pop) rótulos.
- **LSR (Label Switch Router):** Núcleo da rede. Apenas troca (swap) rótulos.
- **LSP (Label Switched Path):** Caminho unidirecional preestabelecido na rede.
- **FEC (Forwarding Equivalence Class):** Grupo de pacotes encaminhados identicamente.

**Estrutura do rótulo (32 bits):**
```
[ Label Value 20 bits | EXP/TC 3 bits | BoS 1 bit | TTL 8 bits ]
```

**Benefícios reais:**
- Core livre de BGP (roteadores P não precisam da tabela de rotas completa).
- Engenharia de Tráfego (RSVP-TE) para otimização de links.
- Transporte unificado (AToM — Any Transport over MPLS).

---

#### 2. BGP — Border Gateway Protocol

**O que é:** Protocolo de roteamento entre Sistemas Autônomos (AS), operando sobre TCP porta 179. Governa o roteamento global da internet usando políticas administrativas.

**Tipos de sessão:**
- **iBGP:** Entre roteadores do mesmo AS.
- **eBGP:** Entre roteadores de ASes diferentes.

**Atributos de decisão (ordem de preferência):**
1. Weight (Cisco local)
2. Local Preference
3. AS Path (menor = preferido)
4. MED (Multi-Exit Discriminator)
5. Peer type (eBGP > iBGP)
6. IGP metric

**Segurança:**
- Autenticação MD5 nas sessões.
- RPKI para validar legimitidade de anúncios de prefixos.
- GTSM para proteção TTL.
- RTBH para mitigação de DDoS.

---

#### 3. Segurança em Infraestrutura ISP/PPPoE

**Camadas de defesa:**

| Camada | Medida | Objetivo |
|--------|--------|----------|
| Autenticação | CHAP/MS-CHAPv2 + RADIUS | Impedir acesso não autorizado |
| Isolamento | VLANs + VRFs por cliente | Conter movimento lateral de ataques |
| Anti-DDoS | RTBH + Sinkhole + Rate Limit | Absorver e desviar ataques volumétricos |
| Hardening | SSH only, ACLs, uRPF, firmware | Reduzir superfície de ataque |
| Monitoramento | SIEM + NetFlow + Baseline | Detectar anomalias antes do impacto |

---

### Glossário de Conceitos

| Termo | Definição |
|-------|-----------|
| **MPLS** | Multi-Protocol Label Switching. Encaminhamento por rótulos na "camada 2.5". |
| **LSP** | Label Switched Path. Caminho unidirecional preestabelecido no MPLS. |
| **FEC** | Forwarding Equivalence Class. Grupo de pacotes tratados identicamente. |
| **LER** | Label Edge Router. Roteador de borda que insere/remove rótulos. |
| **LSR** | Label Switch Router. Roteador de núcleo que troca rótulos. |
| **PHP** | Penultimate Hop Popping. Remoção do rótulo no penúltimo salto para otimizar o roteador de saída. |
| **LDP** | Label Distribution Protocol. Protocolo para distribuição de rótulos entre LSRs. |
| **BGP** | Border Gateway Protocol. Protocolo de roteamento inter-AS que governa a internet. |
| **AS** | Autonomous System. Conjunto de redes sob uma única política de roteamento. |
| **iBGP** | Internal BGP. Sessão BGP entre roteadores do mesmo AS. |
| **eBGP** | External BGP. Sessão BGP entre roteadores de ASes diferentes. |
| **RPKI** | Resource Public Key Infrastructure. Validação criptográfica de origem de prefixos BGP. |
| **RTBH** | Remote Triggered Black-Hole. Técnica BGP para descartar tráfego DDoS na borda da rede. |
| **Sinkholing** | Redirecionamento de tráfego malicioso para análise em vez de descarte. |
| **BGP Flowspec** | Extensão BGP para propagar regras de filtragem de tráfego (ACLs dinâmicas) pela rede. |
| **AAA** | Authentication, Authorization and Accounting. Framework de controle de acesso. |
| **RADIUS** | Remote Authentication Dial-In User Service. Protocolo para AAA centralizado. |
| **uRPF** | Unicast Reverse Path Forwarding. Descarta pacotes com endereço de origem inconsistente. |
| **SYN Cookie** | Mecanismo de proteção contra SYN Flood sem alocar estado de conexão. |
| **DDoS** | Distributed Denial of Service. Ataque que usa múltiplas origens para exaurir recursos. |
| **Beaconing** | Padrão de tráfego de malware comunicando-se periodicamente com servidor C&C. |
| **C&C** | Command and Control. Servidor que controla dispositivos infectados em uma botnet. |
| **GTSM** | Generalized TTL Security Mechanism. Proteção BGP baseada em valor TTL dos pacotes. |
| **PHP** | Penultimate Hop Popping. O roteador penúltimo remove o rótulo MPLS externo. |
| **AToM** | Any Transport over MPLS. Transporte de L2 (Ethernet, ATM, FR) sobre backbone MPLS. |
| **VRF** | Virtual Routing and Forwarding. Instância de tabela de roteamento virtual para isolamento. |
| **BoS** | Bottom of Stack. Bit no rótulo MPLS que indica o último rótulo da pilha (valor 1). |
| **LFIB** | Label Forwarding Information Base. Tabela de encaminhamento baseada em rótulos MPLS. |

---

### Prompts Reutilizáveis para Revisões Futuras

#### Exploração Conceitual
```
Explique [conceito] usando uma analogia com situações do cotidiano e
depois mostre como ele funciona tecnicamente com um exemplo de rede real.
```

#### Configuração Prática
```
Mostre a configuração passo a passo de [protocolo/feature] em um roteador Cisco,
usando endereços fictícios da rede 10.0.0.0/8 e AS 65001/65002.
Inclua os comandos de verificação e o output esperado.
```

#### Diagnóstico de Problemas
```
Quais são os 5 problemas mais comuns em [BGP/MPLS/PPPoE] e como diagnosticar
cada um deles com comandos show e debug? Organize por sintoma → causa → solução.
```

#### Segurança e Hardening
```
Liste todas as medidas de segurança necessárias para proteger [roteador/protocolo]
em um ambiente de ISP. Organize por: crítico, recomendado e opcional.
Para cada item, informe o comando de configuração correspondente.
```

#### Comparação de Tecnologias
```
Compare [tecnologia A] com [tecnologia B] em uma tabela com os critérios:
caso de uso, complexidade, escalabilidade, segurança e quando escolher cada uma.
```

#### Revisão de Glossário
```
Crie 10 perguntas de múltipla escolha sobre [tema], com gabarito comentado,
cobrindo os conceitos do glossário. Nível: [básico/intermediário/avançado].
```

#### Troubleshooting de Segurança
```
Um roteador concentrador PPPoE está sob ataque de botnet. Descreva passo a passo
o processo de: 1) identificação do ataque, 2) contenção imediata,
3) mitigação definitiva, 4) documentação pós-incidente.
```

---

## Tecnologias e Ferramentas Utilizadas

- **NotebookLM (Google)** — IA para curadoria e consulta das 48 fontes
- **GitHub** — Versionamento e publicação do caderno temático
- **Cisco IOS** — Plataforma de referência para configurações práticas
- **Protocolos:** MPLS, BGP, LDP, RSVP-TE, PPPoE, RADIUS, RPKI

---

## Sobre este Projeto

Desenvolvido como entrega do **Desafio de Projeto** da [DIO — Digital Innovation One](https://www.dio.me/), com foco em demonstrar maturidade técnica em engenharia de prompts aplicada a redes de telecomunicações.

**Plataforma de IA:** NotebookLM + 48 fontes técnicas

---

*Bons estudos! 🚀*
