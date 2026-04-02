# Visão Geral do Projeto

## 📌 Introdução
O **Security Scanner Web** surge como uma ferramenta de análise de segurança para desenvolvedores que operam sob a premissa de "Segurança por Design". Ele automatiza o check-list básico de segurança de uma aplicação web, consolidando diversas ferramentas de terminal em uma interface única e rápida.

## 🛑 Problema que Resolve
Muitos sites e APIs são publicados sem configurações básicas de segurança. Validar manualmente se o HTTPS está correto, se os cookies estão protegidos e se os headers de segurança foram configurados corretamente é um processo repetitivo e sujeito a erro humano. O scanner automatiza essa validação inicial, economizando tempo e aumentando a precisão.

## 👥 Público-Alvo
- **Desenvolvedores Full Stack**: Para validar suas próprias aplicações antes do deploy.
- **Estudantes de Cibersegurança**: Como um estudo de caso prático sobre como funcionam os scans de segurança passiva.
- **Analistas de Segurança Júnior**: Para realizar triagens rápidas em ativos de rede e URLs.
- **Engenheiros de QA**: Para incluir checks de segurança básicos em seus testes de fumaça.

## 🎯 Escopo

### ✅ O que o sistema cobre:
- **Protocolos**: Validação de HTTP e HTTPS.
- **Headers de Segurança**: Verificação de CSP, HSTS, X-Frame-Options, X-Content-Type-Options e Referrer-Policy.
- **Cookies**: Inspeção de atributos `Secure`, `HttpOnly` e `SameSite`.
- **Exposição de Rede**: Varredura de portas de serviços críticos conhecidos (FTP, SSH, Telnet, HTTP, HTTPS, MySQL, etc.).
- **Scoring**: Geração de um índice numérico de confiança e saúde de segurança.

### ❌ O que o sistema NÃO cobre:
- **Vulnerabilidades Ativas**: SQL Injection, XSS (com payload), CSRF (com exploração).
- **Brute Force**: O scanner não tenta quebrar senhas.
- **Análise de Código Estática (SAST)**: Ele não analisa o código-fonte da aplicação.
- **Vulnerabilidades de Camada de Aplicação Complexas**: Business logic flaws ou IDs previsíveis.

> [!NOTE]
> Este projeto é focado em **identificação de má configuração (Security Misconfiguration)**, que é um dos itens recorrentes no OWASP Top 10.
