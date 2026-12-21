# Simulação Educacional de Malware com Python (DIO Cyber)

Projeto prático desenvolvido para fins estritamente educacionais e de laboratório, simulando o comportamento de **Ransomware** e **Keylogger** em ambiente controlado no Windows 11, com foco em análise de funcionamento, tratamento de falhas e medidas de defesa.

> **Aviso Legal:** Todo o código deste repositório foi criado exclusivamente para estudo, validação de conceitos e portfólio técnico. Não execute estes scripts fora de um ambiente isolado e sem autorização expressa.

---

## Estrutura do Repositório

```text
KEYLOGGER/
├── README.md
├── ransoware.py          # Criptografia simétrica de arquivos de teste (Fernet)
├── descriptografar.py    # Restauração dos arquivos usando chave.key
├── keylogger.py          # Captura local de teclas em log.txt com pynput
├── kyelogger_email.py    # Captura em memória + envio periódico via SMTP (Timer)
└── images/               # (Opcional) Prints de execução e testes
```

> Arquivos gerados em tempo de execução (`chave.key`, `log.txt`, `LEIA ISSO.txt` e arquivos de teste) não devem ser versionados com dados reais ou credenciais.

---

## Ambiente e Pré-requisitos

- **Sistema operacional:** Windows 11 (testes em diretório dedicado do laboratório)
- **Python:** 3.15 (`py` / `python`)
- **Dependências:**
  - `cryptography` (para `Fernet`)
  - `pynput` (para monitoramento de teclado)

Instalação das dependências:

```powershell
py -m pip install cryptography pynput
```

---

## Módulos Implementados

### 1. Ransomware Simulado (`ransoware.py` e `descriptografar.py`)

- **Geração e carregamento de chave:** utiliza `Fernet.generate_key()` para criar `chave.key` e restaurar os arquivos no `descriptografar.py`.
- **Varredura controlada:** percorre o diretório atual com `os.walk`, ignorando os próprios scripts, `LEIA ISSO.txt` e arquivos `*.key`.
- **Nota de resgate:** gera o arquivo `LEIA ISSO.txt` simulando o aviso clássico de sequestro de dados.
- **Ciclo de recuperação:** validado criptografando arquivos de teste e restaurando o conteúdo original em seguida.

Execução em pasta de teste:

```powershell
python .\ransoware.py
python .\descriptografar.py
```

### 2. Keylogger Simulado (`keylogger.py` e `kyelogger_email.py`)

- **Captura local (`keylogger.py`):** registra caracteres e teclas especiais (`Espaço`, `Enter`, `Tab`, `[BACKSPACE]`, `[ESC]`) em `log.txt` via `keyboard.Listener`, tratando `KeyboardInterrupt` para encerramento limpo.
- **Exfiltração simulada (`kyelogger_email.py`):** acumula eventos em memória e agenda envios periódicos com `threading.Timer` via `smtplib` (`smtp.gmail.com`, porta `587`, `STARTTLS`).

Execução:

```powershell
python .\keylogger.py
python .\kyelogger_email.py
```

---

## Troubleshooting e Aprendizados Práticos

- **PATH e lançador do Python:** quando `pip` não era reconhecido inicialmente, o uso de `py -m pip` e a inclusão da pasta `Scripts` no `PATH` resolveram o ambiente.
- **Sintaxe e indentação:** ajustes em blocos `try/except`, `with` e escopo global de variáveis (`log` e `on_press`) evitaram `SyntaxError`, `IndentationError` e `NameError`.
- **Interpretação de logs:** `[BACKSPACE]` aparece na ordem cronológica das teclas pressionadas (não apaga retroativamente o texto já gravado no `.txt`).
- **Autenticação SMTP / Conta nova:** contas recém-criadas do Google podem restringir `App Passwords` até a conclusão da verificação em duas etapas (2FA) e validações de segurança. Em laboratório, recomenda-se usar variáveis de ambiente ou caixas SMTP de teste (ex.: Mailtrap) em vez de credenciais fixas no código.

---

## Defesa, Detecção e Mitigação

- **Antivírus e EDR:** detecção comportamental e de assinaturas para hooks de teclado (`pynput`), escrita massiva em arquivos e processos Python não assinados.
- **Acesso controlado a pastas e backups:** proteção contra ransomware (ex.: *Controlled Folder Access* no Windows), backups offline/imutáveis e testes periódicos de restauração (RPO/RTO).
- **Firewall e segmentação de rede:** bloqueio de conexões SMTP/saída não autorizadas a partir de estações de trabalho e monitoramento de DNS/TLS.
- **Sandboxing e isolamentos:** execução de amostras e scripts de estudo em VMs com snapshot, sem acesso a credenciais pessoais ou rede produtiva.
- **Conscientização e IAM:** MFA/2FA resistente a phishing, princípio do menor privilégio, rotação de segredos e revisão de anexos/links.