# E-Bike House — Visão Geral da Base de Conhecimento (Protótipo v1.0)

## 1. Propósito
Esta base de conhecimento sintética alimenta o agente de inteligência artificial de atendimento comercial e operacional da **E-Bike House** (operação simulada em Dublin, Irlanda, mercado da União Europeia, moeda Euro €). O objetivo é permitir que o agente consulte dados estruturados, compare modelos reais de bicicletas elétricas, recomende opções adequadas ao perfil do cliente, informe preços e estoque, gerencie fluxos de aluguel, oriente sobre manutenção segura e faça encaminhamentos precisos para a equipe humana.

> **Aviso de Protótipo:** Todos os dados comerciais, preços da loja, estoque, nomes de funcionários, políticas de aluguel e serviços de oficina são **hipotéticos** para fins de demonstração. As especificações técnicas dos modelos de bicicletas são baseadas em modelos reais comercializados na Europa (com itens estimados ou dependentes de versão devidamente sinalizados). As obrigações legais da Irlanda e da União Europeia são baseadas em fontes oficiais (Citizens Information / CCPC / Consumer Rights Act 2022) e separadas das políticas comerciais simuladas.

## 2. Arquitetura de Pastas e Classificação dos Arquivos

| Caminho | Finalidade | Classificação |
| :--- | :--- | :--- |
| `00_README/database_overview.md` | Mapa da arquitetura, chaves relacionais e regras de uso pelo agente. | Essencial |
| `01_COMPANY/company_information.md` | Perfil institucional, endereço fictício em Dublin, horários, canais, departamentos (`DEPT-01` a `DEPT-06`) e responsáveis. | Essencial |
| `02_PRODUCTS/product_catalog.csv` | Catálogo com 14 modelos reais de e-bikes (`EBK-001` a `EBK-014`), especificações técnicas, preços e descrição comercial. | Essencial |
| `02_PRODUCTS/inventory.csv` | Disponibilidade em loja/depósito, cores/tamanhos disponíveis e prazo de reposição por `Product_ID`. | Essencial |
| `02_PRODUCTS/accessories.csv` | Catálogo de acessórios (`ACC-001` a `ACC-012`) com relação de compatibilidade por `Product_ID` para venda complementar. | Complementar (Alta prioridade comercial) |
| `03_SALES/sales_policies.md` | Regras de desconto, pagamentos, financiamento simulado, Cycle to Work Scheme (Irlanda), entregas e propostas (`POL-001` a `POL-004`). | Essencial |
| `03_SALES/product_recommendations.csv` | Matriz de regras de recomendação (`REC-001` a `REC-010`) ligando necessidades do cliente a `Product_ID` e `Accessory_ID`. | Essencial |
| `04_RENTALS/rental_pricing.csv` | Tarifas de aluguel (hora, dia, semana, mês) e caução por `Product_ID`. | Essencial |
| `04_RENTALS/rental_policies.md` | Documentos exigidos, idade mínima, retirada/devolução, atrasos, cancelamento e danos (`POL-005` a `POL-007`). | Essencial |
| `05_MAINTENANCE/maintenance_services.csv` | Tabela de serviços de oficina (`SRV-001` a `SRV-015`) dividida em 5 categorias técnicas e preços em €. | Essencial |
| `05_MAINTENANCE/troubleshooting.csv` | Guia de diagnóstico seguro (`ISS-001` a `ISS-012`), verificações permitidas, alertas de segurança e encaminhamento por `Service_ID` e `Department_ID`. | Essencial |
| `06_POLICIES/warranty_and_returns.md` | Políticas comerciais hipotéticas de garantia e trocas (`POL-008` a `POL-011`) separadas dos direitos legais na Irlanda/UE. | Essencial |
| `07_CUSTOMER_SERVICE/faq.csv` | 36 perguntas e respostas frequentes (`FAQ-001` a `FAQ-036`) em 9 categorias, com referência a `Policy_ID` e `Department_ID`. | Complementar (Acelera respostas diretas) |
| `07_CUSTOMER_SERVICE/routing_rules.csv` | Regras de intenção e encaminhamento (`INT-001` a `INT-010`) com prioridade, dados obrigatórios e setor de destino (`Department_ID`). | Essencial |
| `08_TESTING/conversation_scenarios.md` | 5 cenários de teste (Venda, Aluguel, Manutenção, Garantia e Lacuna de Informação) com rastreamento dos IDs consultados. | Complementar (Validação) |

## 3. Modelo Relacional (Chaves Primárias e Estrangeiras)
- **`Product_ID` (`EBK-001` .. `EBK-014`)**: chave central que conecta `product_catalog.csv` ↔ `inventory.csv` ↔ `accessories.csv` (`Compatible_Products`) ↔ `product_recommendations.csv` ↔ `rental_pricing.csv`.
- **`Accessory_ID` (`ACC-001` .. `ACC-012`)**: conecta `accessories.csv` ↔ `product_recommendations.csv`.
- **`Department_ID` (`DEPT-01` .. `DEPT-06`)**: conecta `company_information.md` ↔ `routing_rules.csv` ↔ `troubleshooting.csv` ↔ `faq.csv`.
- **`Service_ID` (`SRV-001` .. `SRV-015`)**: conecta `maintenance_services.csv` ↔ `troubleshooting.csv`.
- **`Policy_ID` (`POL-001` .. `POL-012`)**: conecta os documentos de políticas (`sales_policies.md`, `rental_policies.md`, `warranty_and_returns.md`) ↔ `faq.csv`.
- **`Intent_ID` (`INT-001` .. `INT-010`)**: conecta `routing_rules.csv` às ações do agente.

## 4. Regras de Ouro para o Agente de IA
1. **Nunca inventar dados**: se um modelo, preço, estoque ou serviço não constar na base, informar a limitação e encaminhar via `routing_rules.csv`.
2. **Autonomia sempre como estimativa**: nunca prometer quilometragem fixa; explicar que depende de terreno, peso total, nível de assistência, vento, pressão dos pneus e temperatura.
3. **Segurança elétrica inegociável**: jamais orientar o cliente a abrir baterias, manipular células de lítio, desmontar motores ou burlar limites de 25 km/h.
4. **Separação legal vs. comercial**: nunca apresentar políticas hipotéticas da loja como direitos legais estatutários.
5. **Coleta mínima no encaminhamento**: solicitar apenas os campos listados em `Required_Information` para a intenção detectada.
