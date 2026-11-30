# Laboratório Prático: Ransomware e Keylogger

> **Aviso de Uso Ético e Educacional:** Este projeto foi desenvolvido exclusivamente para fins educacionais, pesquisa e análise defensiva em um ambiente virtualizado isolado e controlado. A execução de códigos de monitoramento ou criptografia em sistemas sem autorização explícita é ilegal e antiética.

Este repositório documenta um laboratório prático desenvolvido no contexto de um **Bootcamp de Cibersegurança**. O objetivo é simular, de forma controlada, o comportamento de scripts em Python voltados à criptografia de arquivos (**Ransomware**) e à captura de teclas com exfiltração por e-mail (**Keylogger**), analisando impactos e propondo contramedidas defensivas.

---

## 🏗️ 1. Arquitetura e Configuração do Ambiente

O laboratório foi estruturado em máquinas virtuais isoladas no **Oracle VM VirtualBox**, garantindo segurança e previsibilidade durante os testes.

* **Hipervisor:** Oracle VM VirtualBox
* **Topologia de Rede:** Rede *NAT* padrão do VirtualBox (cada VM isolada na interface NAT padrão recebe `10.0.2.15`; a transferência dos artefatos de teste para a VM alvo ocorreu de forma controlada — por exemplo, via pasta compartilhada ou servidor/canal de teste — sem exposição à rede externa).
* **Máquina Atacante (Ambiente de Desenvolvimento/Teste):** Windows 10 — criação e validação dos scripts em Python.
* **Máquina Alvo:** Windows 10 — ambiente controlado para execução dos cenários, geração de evidências e validação de recuperação.

```text
+-----------------------------------+             +-----------------------------------+
|            Windows 10             |  Isolamento |            Windows 10             |
|    (Ambiente de Criação/Teste)    |  VirtualBox |          (Máquina Alvo)           |
|     Interface NAT: 10.0.2.15      |  (Sem exp.  |     Interface NAT: 10.0.2.15      |
|                                   |   externa)  |                                   |
+-----------------------------------+             +-----------------------------------+
```

## 📂 2. Estrutura do Repositório

```
laboratorio-testes-ransomware-keylogger/
│
├── docs/                                     # Evidências visuais dos testes
│   ├── arquivos-alvo.png                     # Estado inicial do arquivo de teste
│   ├── arquivos-alvo-infectado-ransomware.png # Evidência após criptografia
│   ├── arquivos-alvo-restaurado.png          # Evidência da restauração
│   ├── captura-alvo-keylogger.png            # Evidência da captura com log salvo no alvo
│   └── email-captura-alvo-keylogger.png      # Evidência de envio do log para o e-mail do atacante
│
├── KEYLOGGER/                                # Módulo de captura de teclas
│   ├── keylogger.py                          # Registro local de teclas digitadas
│   ├── keylogger_email.py                    # Captura e envio periódico/por e-mail
│   ├── requirements.txt                      # Dependências Python do módulo
│   └── .gitignore
│
├── RANSONWARE/                               # Módulo de simulação de ransomware
│   ├── arquivos_testes/                      # Massa de dados fictícia para teste
│   │   ├── dados_confidenciais.txt
│   │   └── senhas.txt
│   ├── ransonware.py                         # Script de criptografia controlada
│   ├── descriptografar.py                    # Script de reversão/restauração dos arquivos
│   ├── LEIA_ISSO.txt                         # Nota simulada de resgate/instrução
│   ├── requirements.txt                      # Dependências Python do módulo
│   └── .gitignore
│
└── README.md                                 # Documentação principal do projeto
```

## ⚙️ 3. Pré-requisitos e Execução em Ambiente Controlado

1. Ambiente: Execute apenas em máquinas virtuais dedicadas, com snapshot prévio configurado para retorno rápido ao estado limpo.

2. Dependências: Instale os pacotes necessários de cada módulo dentro de um ambiente virtual (venv):

```
Bash

python -m venv .venv
# Windows (PowerShell)
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
```

Ciclo de teste do Ransomware:

Valide o estado inicial dos arquivos em RANSONWARE/arquivos_testes/ (ver docs/arquivo-alvo.png).

Execute RANSONWARE/ransonware.py apenas sobre os arquivos fictícios de teste e observe o resultado (docs/arquivo-alvo-infectado-ransomware.png).

Restaure os arquivos utilizando RANSONWARE/descriptografar.py e/ou o snapshot da VM. Resultado (docs/arquivos-alvo-restaurado.png).

Ciclo de teste do Keylogger:

Execute KEYLOGGER/keylogger.py e no bloco de nota ou similar digite algo, será gerado na raiz do projeto o arquivo log.txt (docs/captura-alvo-keylogger.png).

Encerre o terminal.

Execute KEYLOGGER/keylogger_email.py e no bloco de nota ou similar digite algo, será enviado a captura por email (docs/email-captura-alvo-keylogger.png).

Encerre o terminal.

## 🎯 4. Cenários Práticos Executados

Cenário 1: Simulação de Ransomware e Recuperação

- Vetor simulado: Execução de script malicioso em ambiente de usuário após simulação de entrega via engenharia social ou acesso prévio.

- Comportamento observado: Criptografia dos arquivos fictícios em arquivos_testes/ e geração de orientação/aviso (LEIA_ISSO.txt), com posterior restauração validada por descriptografar.py.

- Artefatos: RANSONWARE/ransonware.py, RANSONWARE/descriptografar.py e RANSONWARE/LEIA_ISSO.txt.

- Evidências: docs/arquivo-alvo.png e docs/arquivo-alvo-infectado-ransomware.png.

- Fatores de risco: Falta de segmentação/permissões restritas, ausência de backups isolados e soluções de endpoint desatualizadas.

Cenário 2: Keylogger com Registro Local

- Vetor simulado: Execução silenciosa de script de captura de eventos de teclado na sessão do usuário.

- Comportamento observado: Registro contínuo das teclas pressionadas em arquivo de log local sem interface gráfica intrusiva.

- Artefato: KEYLOGGER/keylogger.py.

- Fatores de risco: Execução de binários/scripts não confiáveis, permissões excessivas no perfil do usuário e baixa visibilidade comportamental.

Cenário 3: Keylogger com Exfiltração via E-mail

- Vetor simulado: Evolução do cenário de captura de teclas com canal de saída para transmissão dos dados coletados.

- Comportamento observado: Coleta das digitações e envio do conteúdo capturado por e-mail (docs/email-captura-alvo-keylogger.png).

- Artefato: KEYLOGGER/keylogger_email.py.

- Fatores de risco: Ausência de bloqueio/inspeção de tráfego de saída não autorizado, credenciais expostas em scripts e detecção tardia de processos anômalos.

## 🛡️ 5. Recomendações de Mitigação e Defesa

Para reduzir a superfície de ataque e conter ameaças semelhantes em ambientes corporativos, recomenda-se aplicar defesa em profundidade:

Defesa contra Ransomware (Prevenção e Resiliência):

Manter backups offline, imutáveis e versionados (regra 3-2-1) testados periodicamente.

Aplicar o princípio do menor privilégio e restringir execução de scripts não assinados ou vindos de diretórios de usuário (AppData, Temp, Downloads).

Utilizar soluções EDR/AV com detecção comportamental contra renomeação ou criptografia em massa de arquivos e compartilhamentos de rede.

Defesa contra Keyloggers e Exfiltração de Dados:

Habilitar EDR com proteção comportamental contra hooks de teclado/API de captura de entrada e processos suspeitos em execução oculta.

Exigir Autenticação Multifator (MFA) resistente a phishing (como FIDO2/WebAuthn) para reduzir o impacto de credenciais eventualmente capturadas.

Controlar e monitorar o tráfego de saída (egress) no firewall/proxy e proteger segredos (nunca armazenar senhas ou tokens em texto plano no código-fonte).

Identificação, Autenticação e Monitoramento Contínuo:

Exigir senhas fortes (comprimento adequado e verificação contra listas de senhas comprometidas) e políticas de bloqueio/limitação de tentativas em serviços de acesso.

Centralizar logs de endpoint, autenticação e rede em um SIEM para alertar sobre execuções fora do padrão, falhas recorrentes ou conexões externas anômalas.

Desabilitar protocolos e serviços legados inseguros sempre que possível e manter sistemas e aplicações atualizados.

👨‍💻 Autor
Projeto desenvolvido no âmbito do Bootcamp de Cibersegurança, com foco em simulação controlada de ameaças, análise de comportamento, contramedidas defensivas e documentação técnica para portfólio.
