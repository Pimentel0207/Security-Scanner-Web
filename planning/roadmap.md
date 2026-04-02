# Roadmap do Projeto

## 📅 Cronograma de Desenvolvimento (Phases 1-6)

### Fase 1 - Base HTTP
**Objetivo**: Estabelecer conectividade básica e validação de protocolo.
- 🛠️ **Tarefas Técnicas**:
  - Implementar conexão à URL usando `requests`.
  - Capturar o status code da resposta.
  - Verificar se a URL utiliza HTTPS nativamente.
  - Testar redirecionamento automático de HTTP para HTTPS.
- ✅ **Resultado Esperado**: O sistema deve conseguir acessar qualquer URL pública e informar se ela é segura por padrão.

---

### Fase 2 - Headers de Segurança
**Objetivo**: Auditoria de cabeçalhos de resposta HTTP.
- 🛠️ **Tarefas Técnicas**:
  - Identificar a presença dos headers: `Content-Security-Policy`, `Strict-Transport-Security`, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`.
  - Validar se os nomes dos headers estão corretos.
  - Opcional: Analisar o conteúdo do header (ex: CSP 'unsafe-inline' alerta).
- ✅ **Resultado Esperado**: Uma lista detalhada dos headers encontrados e dos faltantes.

---

### Fase 3 - Cookies
**Objetivo**: Verificar a postura de segurança na persistência de sessão.
- 🛠️ **Tarefas Técnicas**:
  - Capturar o header `Set-Cookie` da resposta.
  - Verificar a existência das flags `Secure`, `HttpOnly` e `SameSite`.
  - Gerar alertas para cookies sem as proteções recomendas.
- ✅ **Resultado Esperado**: Auditoria completa dos cookies de sessão com avisos de risco de XSS/Hijacking.

---

### Fase 4 - Score Engine
**Objetivo**: Traduzir a análise técnica em uma pontuação compreensível.
- 🛠️ **Tarefas Técnicas**:
  - Definir o peso de cada item (ex: HSTS faltante = -10, HTTPS ativo = +20).
  - Implementar o algoritmo de cálculo no `score_engine.py`.
  - Criar um sistema de recomendações dinâmicas com base no que foi encontrado.
- ✅ **Resultado Esperado**: Uma nota final de 0 a 100 com o status de "Seguro", "Atenção" ou "Inseguro".

---

### Fase 5 - Port Scanner
**Objetivo**: Identificar portas de rede expostas desnecessariamente.
- 🛠️ **Tarefas Técnicas**:
  - Implementar varredura de portas usando a biblioteca `socket`.
  - Definir uma lista de portas críticas a serem testadas (21, 22, 23, 25, 80, 443, 3306, 5432, 27017).
  - Adicionar timeout para evitar travamentos em portas filtradas.
- ✅ **Resultado Esperado**: Lista resumida das portas abertas no IP de destino da URL analisada.

---

### Fase 6 - Interface CLI e Futuro Web
**Objetivo**: Melhorar a experiência do usuário e usabilidade.
- 🛠️ **Tarefas Técnicas**:
  - Criar um CLI interativo e colorido usando `argparse` e bibliotecas de estilo (como `colorama` ou `rich`).
  - [Opcional] Preparar a estrutura para uma versão web com `FastAPI`.
  - Exportação de relatório em formato `.txt`.
- ✅ **Resultado Esperado**: Uma ferramenta profissional que pode ser utilizada via terminal de forma amigável.
