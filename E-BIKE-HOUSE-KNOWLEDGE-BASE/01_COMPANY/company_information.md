# Módulo A — Identidade e Funcionamento da Loja (E-Bike House)

## 1. Perfil Institucional (Dados Hipotéticos de Simulação)
- **Nome Comercial:** E-Bike House Ireland Ltd. (nome fantasia: **E-Bike House**)
- **País e Mercado de Atuação:** Irlanda (sede em Dublin) e entregas em toda a República da Irlanda; suporte a envios selecionados para a União Europeia mediante cotação.
- **Endereço Fictício da Loja Física & Oficina:** Unit 14, Grand Canal Dock Business Park, Macken Street, Dublin 2, D02 XY99, Irlanda.
- **Moeda Oficial:** Euro (€).
- **Idiomas de Atendimento:** Português (equipe comercial e técnica brasileira na loja) e Inglês.

## 2. Horários de Funcionamento
- **Loja Física e Show-room:** Segunda a Sexta, 09:00 às 18:30 | Sábado, 09:30 às 17:00 | Domingo e Feriados Bancários (Bank Holidays): Fechado.
- **Oficina Técnica:** Segunda a Sexta, 08:30 às 18:00 | Sábado, 09:30 às 14:00 (apenas entregas e triagem rápida).
- **Atendimento Digital (Agente IA):** 24/7 para consultas, orçamentos preliminares e triagem; encaminhamentos humanos respondidos em até **2 horas úteis** dentro do horário comercial.

## 3. Canais de Atendimento
- **Chat Web / WhatsApp Comercial:** +353 1 555 0142 (fictício)
- **E-mail Geral:** `atendimento@ebikehouse-demo.ie` (fictício)
- **E-mail Oficina e Suporte Técnico:** `oficina@ebikehouse-demo.ie` (fictício)
- **E-mail Garantias:** `garantias@ebikehouse-demo.ie` (fictício)
- **Test-ride e Retirada Presencial:** Agendamento prévio recomendado na unidade Grand Canal Dock, Dublin 2.

## 4. Serviços Oferecidos
1. Venda de bicicletas elétricas novas (urbanas, trekking, mountain/eMTB, cargo e dobráveis).
2. Venda de acessórios, peças originais e carregadores.
3. Aluguel de e-bikes por hora, dia, semana ou mês (turismo, testes prolongados e uso corporativo).
4. Oficina especializada em manutenção preventiva, corretiva, diagnósticos eletrônicos (Bosch, Shimano, Yamaha, Specialized) e substituição de componentes.
5. Suporte ao esquema governamental irlandês *Cycle to Work Scheme* (simulação comercial).

## 5. Departamentos e Responsáveis Fictícios

| Department_ID | Departamento | Responsável Fictício | Escopo Principal | E-mail Interno (Fictício) |
| :--- | :--- | :--- | :--- | :--- |
| `DEPT-01` | Sales Department (Vendas) | **Lucas Ferreira** (Gerente Comercial) & **Mariana Costa** (Consultora Sênior) | Orçamentos, recomendações personalizadas, reservas de compra, propostas corporativas e Cycle to Work. | `vendas@ebikehouse-demo.ie` |
| `DEPT-02` | Rental Department (Aluguel) | **Rafael Oliveira** (Coordenador de Frota) | Reservas de aluguel, verificação de documentos, caução, extensões de prazo e entregas de frota. | `aluguel@ebikehouse-demo.ie` |
| `DEPT-03` | Technical Support (Suporte Técnico & Oficina) | **Thiago Mendes** (Líder Técnico Certificado Bosch/Shimano) | Diagnósticos, agendamentos de revisão, reparos mecânicos e falhas elétricas/códigos de erro. | `oficina@ebikehouse-demo.ie` |
| `DEPT-04` | Warranty Department (Garantias & Pós-Venda) | **Camila Santos** (Especialista de Pós-Venda) | Abertura de chamados de garantia, análise de defeitos de fábrica, trocas e reembolsos. | `garantias@ebikehouse-demo.ie` |
| `DEPT-05` | Customer Service (Atendimento ao Cliente) | **Beatriz Almeida** (Atendimento & Logística) | Status de pedidos, agendamentos de retirada/entrega, dúvidas gerais e pagamentos. | `atendimento@ebikehouse-demo.ie` |
| `DEPT-06` | Store Manager (Gerência da Loja) | **Henrique Souza** (Diretor de Operações) | Reclamações críticas, exceções comerciais, acordos especiais e escalonamentos graves. | `gerencia@ebikehouse-demo.ie` |

## 6. Procedimentos Gerais de Atendimento
1. **Identificação da Intenção:** O agente identifica o objetivo do cliente e consulta `routing_rules.csv` (`Intent_ID`).
2. **Resolução em Primeiro Nível:** Se a dúvida puder ser respondida com dados do catálogo, estoque, preços, políticas ou FAQ, o agente responde de forma direta e completa.
3. **Qualificação Comercial:** Em consultas de compra, o agente coleta orçamento, tipo de uso e distância antes de comparar modelos (`product_recommendations.csv`).
4. **Encaminhamento Estruturado:** Quando houver necessidade de ação humana (fechamento de venda, reserva de aluguel, agendamento de oficina, reclamação ou ausência de informação na base), o agente coleta **exclusivamente** os campos de `Required_Information` e transfere para o `Department_ID` correspondente.
