# Arquitetura do Sistema

## 🏗️ Design de Módulos
O projeto segue o princípio de responsabilidade única (Single Responsibility Principle) e modularização clara. Abaixo, descrevemos os principais componentes:

### 1. `main.py`
**Responsabilidade**: Ponto de entrada do sistema.
- Gerencia argumentos de linha de comando (CLI).
- Orquestra a execução de todos os módulos de análise.
- Consolida e exibe o relatório final ao usuário.

### 2. `scanner/http_checker.py`
**Responsabilidade**: Validação de conectividade e protocolo.
- Tenta conexões via HTTP e HTTPS.
- Verifica redirecionamentos (301, 302).
- Valida o certificado SSL/TLS (status de validade, emissor).

### 3. `scanner/header_analyzer.py`
**Responsabilidade**: Inspeção de cabeçalhos de resposta HTTP.
- Busca por headers de segurança recomendados (CSP, HSTS, etc.).
- Identifica revelação de versões de servidor (Server, X-Powered-By) que possam auxiliar atacantes.

### 4. `scanner/cookie_analyzer.py`
**Responsabilidade**: Auditoria de cookies de sessão.
- Captura cookies da resposta HTTP.
- Verifica se as flags `Secure`, `HttpOnly` e `SameSite` estão configuradas corretamente.

### 5. `scanner/port_scanner.py`
**Responsabilidade**: Varredura de rede.
- utiliza a biblioteca `socket` para testar a abertura de portas comuns.
- Identifica serviços expostos desnecessariamente (SSH, FTP, DB).

### 6. `scanner/score_engine.py`
**Responsabilidade**: Inteligência de pontuação.
- Atribui pesos a cada vulnerabilidade ou erro de configuração encontrado.
- Calcula a pontuação final (0 a 100).
- Gera recomendações textuais baseadas nos resultados.

---

## 🔄 Fluxo de Execução
A análise segue o seguinte fluxo linear:

```mermaid
graph TD
    A[Usuário/CLI] -->|Fornece URL| B[main.py]
    B --> C[http_checker.py]
    C -->|Status| D[header_analyzer.py]
    D -->|Headers| E[cookie_analyzer.py]
    E -->|Cookies| F[port_scanner.py]
    F -->|Portas| G[score_engine.py]
    G -->|Relatório + Score| B
    B -->|Exibição| H[Relatório Final]
```

## 📊 Diagrama Textual Simples
1. **Entrada de URL**: `https://example.com`
2. **Processamento**:
   - `HTTP`: HTTPS está ativo? Sim (+10)
   - `Headers`: HSTS está presente? Não (-10)
   - `Cookies`: Flag HttpOnly faltante (-5)
   - `Portas`: Porta 80 aberta? Redireciona (+5)
3. **Cálculo**: Total = 100 - (Penalidades) + (Bônus)
4. **Saída**: Score: 90/100
