# Segurança e Ética de Desenvolvimento

## 🛡️ Boas Práticas de Desenvolvimento Seguro
Como desenvolvedores, devemos garantir que o próprio scanner não se torne um vetor de ataque ou bug:
- **Tratamento de Exceções**: O sistema deve lidar com timeouts e erros DNS de forma limpa, sem expor stack traces.
- **Validação de Inputs**: A URL de entrada deve ser normalizada para evitar `SSRF (Server-Side Request Forgery)` caso o scanner seja exposto via API no futuro.
- **User-Agent Customizado**: Identificar o scanner claramente nas requisições HTTP (ex: `Security-Scanner-Bot/1.0`).

## ⚠️ Limitações do Scanner
O **Security Scanner Web** é uma ferramenta de auditoria **passiva e inicial**:
- Ele não substitui scanners profissionais como Burp Suite, OWASP ZAP ou Nessus.
- Ele foca em **superfície de ataque externa (headers, certificados e portas)**.
- Vulnerabilidades lógicas e falhas dentro do backend não são detectadas.

## ⚖️ Uso Ético e Legal
O uso de ferramentas de varredura de rede e portas tem implicações legais:
- **Atenção**: Varredura de portas (Port Scanning) pode ser detectada por sistemas de IDS/IPS e ser interpretada como tentativa de intrusão.
- **Regra de Ouro**: Apenas utilize este scanner em URLs de sua propriedade ou que você possua permissão explícita para auditar.
- **Uso Malicioso**: O uso para atividades ilícitas é estritamente proibido e este software é fornecido apenas para fins educacionais e de defesa.

## 🌐 Cuidados com Requisições Externas
Ao lidar com sites externos, o scanner deve ser resiliente:
- **Timeout**: Nunca deixe uma requisição aberta indefinidamente; use timeouts curtos (ex: 5-10s).
- **Max Redirects**: Limite o número de redirecionamentos seguidos pelo `requests` para evitar loops infinitos.
- **Verificação de SSL**: O scanner deve permitir desativar a verificação de SSL apenas para reportar falhas, mas deve encorajar sempre o uso de certificados válidos.
