# Security Scanner Web 🛡️

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![License](https://img.shields.io/badge/License-MIT-green.svg)
![Cybersecurity](https://img.shields.io/badge/Focus-Cybersecurity-red.svg)

## 📋 Descrição do Projeto

O **Security Scanner Web** é uma ferramenta de análise de segurança passiva desenvolvida em Python. Seu objetivo é realizar uma auditoria rápida e eficiente em aplicações web, identificando configurações críticas de segurança, headers ausentes, vulnerabilidades em cookies e exposição de portas comuns.

Desenvolvido com foco em **simplicidade, performance e precisão**, este scanner é ideal para desenvolvedores que desejam validar o "health check" de segurança de seus deploys ou para estudantes de segurança defensiva.

## 🎯 Objetivo

Fornecer uma visão clara e pontuada sobre a postura de segurança de uma URL, automatizando verificações que seriam exaustivas se feitas manualmente, e consolidando-as em um relatório de score acionável.

## 🚀 Funcionalidades Principais

- **HTTPS Validation**: Verifica a presença e redirecionamento forçado para conexões seguras.
- **Security Headers Audit**: Análise profunda de headers como `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, entre outros.
- **Cookie Analysis**: Verifica a presença das flags `Secure` e `HttpOnly` em cookies de sessão.
- **Port Scanning**: Varredura rápida de portas de serviço comuns (80, 443, 21, 22, 3306, etc.).
- **Scoring System**: Algoritmo ponderado que gera uma nota final de 0 a 100 com recomendações de melhoria.

## 🛠️ Tecnologias Utilizadas

- **Linguagem**: [Python 3.9+](https://www.python.org/)
- **Bibliotecas Core**:
  - `requests`: Para comunicação HTTP/HTTPS.
  - `socket`: Para varredura de portas de baixo nível.
  - `ssl`: Para validação de certificados e protocolos.
  - `urllib3`: Para gerenciamento de conexões e warnings de SSL.

## 🔄 Como o Sistema Funciona

O fluxo de análise segue uma arquitetura modular:

1. **Entrada**: Usuário fornece uma URL (ex: `https://example.com`).
2. **Normalização**: O sistema valida e prepara a URL.
3. **Módulos de Análise**:
   - O `HTTP Checker` valida o protocolo.
   - O `Header Analyzer` busca por políticas de segurança.
   - O `Cookie Analyzer` inspeciona a persistência.
   - O `Port Scanner` testa a superfície de ataque em nível de transporte.
4. **Processamento**: O `Score Engine` consolida os booleanos e valores em uma pontuação.
5. **Saída**: Exibição de um relatório detalhado via CLI.

## 📝 Exemplo de Uso

### Entrada:
```bash
python main.py --url https://meusite.com.br
```

### Saída:
```text
[+] Iniciando análise em: https://meusite.com.br
[+] Validando HTTPS... [OK]
[+] Analisando Headers de Segurança...
    - CSP: Em falta [-10]
    - HSTS: Presente [+5]
    - X-Frame-Options: Presente [+5]
[+] Verificando Cookies...
    - Flag Secure: Presente
    - Flag HttpOnly: Ausente [-5]
[+] Varrendo portas básicas... (80, 443, 21)
    - Port 21 (FTP): ABERTA [ALERTA]

-----------------------------------------
SCORE FINAL: 75/100 (Nível: MÉDIO)
Recomendação: Implemente CSP e adicione a flag HttpOnly nos cookies.
-----------------------------------------
```

## 📂 Estrutura de Pastas

```text
security-scanner/
│
├── scanner/
│   ├── http_checker.py     # Validação de protocolo e SSL
│   ├── header_analyzer.py  # Inspeção de headers HTTP
│   ├── cookie_analyzer.py  # Verificação de flags de segurança
│   ├── port_scanner.py     # Scanning de rede com sockets
│   ├── score_engine.py     # Lógica de pontuação e peso
│
├── main.py                 # Ponto de entrada (CLI)
├── requirements.txt        # Dependências do projeto
└── README.md               # Documentação principal
```

## ⚙️ Como Rodar (Futuro)

1. Clone o repositório:
   ```bash
   git clone https://github.com/seu-usuario/security-scanner-web.git
   ```
2. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
3. Execute o scanner:
   ```bash
   python main.py --url <URL>
   ```

## 🛡️ Diferenciais Técnicos

- **Zero Dependências Pesadas**: Foca em bibliotecas padrão e no `requests`, mantendo o binário leve.
- **Ponderação Inteligente**: O score não é apenas somatório; vulnerabilidades críticas (como portas abertas desnecessárias) têm maior peso negativo.
- **Relatório Clean-Code**: Código estruturado para ser facilmente extensível (Open-Closed Principle).

## 🔮 Melhorias Futuras

- Suporte a verificação de subdomínios.
- Exportação de relatórios em JSON/PDF.
- Integração com APIs de reputação de IP (VirusTotal, AbuseIPDB).
- Interface Web moderna com FastAPI e TailwindCSS.
