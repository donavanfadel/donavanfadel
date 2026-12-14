# Olá, eu sou o Donavan 👋

**Gestor de TI e IA** · construo agentes, automações e camadas de IA em cima de sistemas e bancos de dados reais.

🤖 Trabalho com IA aplicada à operação: conectar modelos a ERPs, servidores e processos, e fazer isso de um jeito seguro e auditável.
💼 Fundador da **Fadel Sistemas Inteligentes**, consultoria em TI e IA.

---

## 🧠 Como eu trabalho com IA

- 🔒 **Somente leitura por padrão.** IA conectada a banco de dados nunca escreve. Toda consulta passa por um guard *default-deny*.
- 🙋 **A palavra final é de uma pessoa.** A IA investiga, diagnostica e sugere. Pagar, apagar, enviar ou aplicar mudança só acontece com um clique humano.
- 📏 **Regras no repositório, não na memória.** Limites do agente ficam escritos no `CLAUDE.md` do projeto, porque um agente autônomo testa as bordas.
- ✅ **Teste antes de confiar.** Conjunto *golden* de perguntas com resposta conhecida pra validar cada versão.
- 💸 **Custo e latência também são requisito.** Prompt caching, consultas certificadas e reescrita de SQL pra usar índices.

---

## 🚀 Projetos

### ⚖️ Processa Já · [`pequenas-causas-ai`](https://github.com/donavanfadel/pequenas-causas-ai)
Open source. Um agente monta uma ação no Juizado Especial Cível: coleta os dados do caso, redige a petição, abre o site do tribunal e preenche o peticionamento. O login fica com o usuário.
`Python` `Claude Code` `Playwright MCP` `agente de navegador`

### 🗣️ MedLayer · camada semântica sobre ERP (privado)
Text-to-SQL sobre o PostgreSQL de um ERP: o gestor pergunta em português e recebe a resposta com os dados.
- 🔒 SQL Guard *default-deny* e consultas certificadas plugadas na rota `/ask`
- ⚡ `IndexFriendlyRewriter`: consultas **14x mais rápidas**
- 💸 Prompt caching: **76% menos custo**, resposta em cerca de 2 segundos
- ✅ Validação com teste *golden*

`Python` `FastAPI` `asyncpg` `PostgreSQL` `Claude API` `JWT`

### 📈 Lastrum · inteligência do ciclo de receita (privado)
IA com acesso somente leitura ao ERP que segue cada valor do atendimento ao faturamento, ao pagamento e à contabilidade, e aponta onde a receita se perdeu. Pensado como SaaS multi-cliente.
`PostgreSQL` `Claude API` `SaaS`

### 🛡️ Micro SOC (privado)
SOC enxuto com ferramentas nativas do Windows: eventos de mais de 130 estações via Windows Event Forwarding, classificação MITRE ATT&CK, checagem de LGPD e a Claude API escrevendo a narrativa de cada incidente.
🔜 Próxima versão: IA integrada ao Zabbix e ao pfSense, explicando a causa raiz e quem alterou o quê, e pedindo aprovação antes de qualquer ajuste.
`PowerShell` `WEF` `IIS` `Claude API`

### 🔌 IA conectada à operação
Claude ligado ao banco do ERP e aos servidores e microssistemas do ambiente. Depois de treinado no contexto, ele mapeia o ambiente e mostra em tempo real o que corrigir e otimizar. Um problema que levava até 6 dias pra resolver passou a levar 30 minutos.

### 🏛️ SENADO · mesa de agentes
Agentes com personalidades diferentes, construídos a partir de clones de pessoas reais, que debatem um tema antes da decisão.
`Claude Code` `multiagente` `skills`

### 🧩 Skills e ferramentas menores
- 🎬 Skill de roteiro pra teleprompter que gera vídeos sobre IA no meu formato
- 📱 Skill que limpa bloatware de fábrica do Android
- 🧾 Emissor de NFS-e no padrão nacional pra várias empresas (em desenvolvimento)

---

## 🎬 IA no dia a dia, em vídeo

No TikTok, como **Dônavan Fadel | Gestor de IA**, mostro IA como ferramenta de trabalho pra quem não é da área. Série **"Você está usando a IA errado"**, com um vídeo por dia.

---

## 🧰 Stack

**IA:** `Claude API` `Claude Code` `MCP` `Playwright MCP` `agentes` `skills` `Text-to-SQL` `prompt caching`
**Dados e back-end:** `Python` `FastAPI` `PostgreSQL` `SQL Server` `asyncpg`
**Infra e segurança:** `Windows Server` `Active Directory` `pfSense` `Zabbix` `GLPI` `PowerShell` `MITRE ATT&CK`

🎓 Especialização em Governança de TI e Cibersegurança (Unicamp) · extensão em Governança e Compliance de IA

---

## 📫 Contato

[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/donavanfadel)
[![Instagram](https://img.shields.io/badge/-Instagram-E4405F?style=flat-square&logo=instagram&logoColor=white)](https://www.instagram.com/DonavanFadel)
[![YouTube](https://img.shields.io/badge/-YouTube-FF0000?style=flat-square&logo=youtube&logoColor=white)](https://www.youtube.com/DonavanFadel)
