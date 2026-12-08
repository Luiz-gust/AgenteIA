# Módulo de Testes — Cenários Práticos de Conversação

Estes cenários validam a capacidade do agente de cruzar múltiplas tabelas usando identificadores consistentes (`Product_ID`, `Accessory_ID`, `Service_ID`, `Policy_ID`, `Intent_ID`, `Department_ID`).

---

## Cenário 1 — Venda: Deslocamento Diário com Orçamento de €2.500
**Cliente:** *"Olá! Preciso de uma bicicleta elétrica para ir trabalhar todo dia em Dublin, uns 18 km por dia no total. Meu orçamento máximo é €2.500. O que vocês têm?"*

**Consulta na Base:**
- `product_recommendations.csv` → `REC-001` (orçamento €2.000–2.500, commuting).
- `product_catalog.csv` + `inventory.csv` → `EBK-010` (**Raleigh Motus Tour**, €2.390, `In Stock`, 7 unidades em Dublin 2 Warehouse, Bosch Active Line Plus 50 Nm, 500 Wh, quadro Lowstep) vs. `EBK-006` (**Giant Explore E+ 2**, €2.890, `In Stock`, 6 unidades, SyncDrive Sport 2 70–75 Nm, 625 Wh — opção caso possa esticar €390).
- `accessories.csv` → `ACC-003` (U-Lock Kryptonite €135) e `ACC-006` (Alforjes Ortlieb €149) com regra `POL-001` (10% de desconto comprando 2+ acessórios).
- `routing_rules.csv` → `INT-001` (`DEPT-01`).

**Resposta Esperada do Agente:**
- Confirma necessidade (18 km/dia em Dublin, orçamento €2.500).
- Apresenta a **Raleigh Motus Tour (€2.390)** como escolha ideal dentro do orçamento, pronta para entrega/retirada (`In Stock`), destacando motor Bosch 50 Nm, bateria de 500 Wh (autonomia estimada de 60–105 km, variando conforme clima/terreno/assistência) e quadro baixo com para-lamas, luzes e bagageiro.
- Compara brevemente com a **Giant Explore E+ 2 (€2.890)** caso queira mais torque (70–75 Nm) e bateria maior (625 Wh) por €390 acima do teto.
- Sugere de forma sutil o combo para chuva e segurança em Dublin: cadeado `ACC-003` (€135) + alforje impermeável `ACC-006` (€149) com **10% de desconto** no pacote de acessórios (`POL-001`).
- Convida para test-ride ou reserva de 48h coletando nome e e-mail para encaminhar ao time de Vendas (`DEPT-01`, Lucas Ferreira / Mariana Costa).

---

## Cenário 2 — Aluguel por Uma Semana (Bilíngue / EN-PT)
**Cliente:** *"Hi! Do you offer weekly rentals? How much is it, is a deposit required, and what documents do I need?"*

**Consulta na Base:**
- `rental_pricing.csv` → modelos `Available` (`EBK-010` €175/sem, `EBK-001` €220/sem, `EBK-006` €220/sem, `EBK-013` €220/sem, `EBK-005` €245/sem, `EBK-003` €260/sem) + cauções (€200 a €300 nos urbanos/trekking; €400–€450 em cargo/eMTB).
- `rental_policies.md` → `POL-005`, `POL-006`, `POL-007`.
- `routing_rules.csv` → `INT-004` (`DEPT-02`).

**Resposta Esperada do Agente (em inglês, acompanhando o idioma do cliente):**
- Confirma que oferece aluguel semanal com capacete, cadeado e carregador incluídos, citando opções disponíveis (a partir de **€175/semana** na Raleigh Motus Tour até **€260/semana** na Cube Kathmandu Hybrid Pro 625, ou €310–€350 para cargo/eMTB sob reserva prévia).
- Informa a caução (*security deposit*) pré-autorizada no cartão (**€200 a €450** conforme o modelo, estornada em até 3 dias úteis após devolução sem danos).
- Lista os documentos: idade mínima de **18 anos**, documento oficial com foto, comprovante de endereço na Irlanda (ou reserva de hotel em Dublin) e cartão nominal.
- Coleta modelo desejado, datas de retirada/devolução, nome e e-mail para encaminhar ao Rental Department (`DEPT-02`).

---

## Cenário 3 — Manutenção: Bateria Não Carrega
**Cliente:** *"Minha bicicleta elétrica não está carregando de jeito nenhum. O que eu faço?"*

**Consulta na Base:**
- `troubleshooting.csv` → `ISS-001` (Bateria não carrega), gravidade Média/Alta, `Related_Service_ID`: `SRV-008` (€45,00), `Department_ID`: `DEPT-03`.
- Regra de segurança: nunca orientar abrir bateria ou carregador.

**Resposta Esperada do Agente:**
- Faz perguntas de diagnóstico rápido e seguro: a luz do carregador acende? A bateria estava exposta a frio intenso (<0°C) ou calor (>40°C)?
- Orienta verificações seguras (`ISS-001`): testar outra tomada, aguardar a bateria atingir temperatura ambiente (10–25°C) e checar visualmente se há sujeira nos pinos **sem usar objetos metálicos e sem jamais abrir a bateria ou o carregador**.
- Informa que, se não resolver, é necessária avaliação presencial na oficina (`DEPT-03`, Thiago Mendes) com diagnóstico eletrônico oficial (`SRV-008`, €45,00, ~45 min — ou sem custo se coberto por garantia).
- Solicita modelo da e-bike, nome e contato para agendar na unidade Dublin 2.

---

## Cenário 4 — Garantia: Problema na Bateria Após 4 Meses de Uso
**Cliente:** *"Comprei uma Cube Kathmandu Hybrid Pro 625 com vocês há 4 meses e a bateria começou a desligar sozinha com 40% de carga."*

**Consulta na Base:**
- `product_catalog.csv` → `EBK-003` (bateria Bosch PowerTube 625 Wh).
- `warranty_and_returns.md` → `POL-008`, `POL-011` + Seção 2 (*Consumer Rights Act 2022* da Irlanda: nos primeiros 12 meses presume-se que o defeito já existia na compra; responsabilidade é do vendedor).
- `maintenance_services.csv` → `SRV-009` (avaliação de bateria).
- `routing_rules.csv` → `INT-006` (`DEPT-04`).

**Resposta Esperada do Agente:**
- Confirma o modelo (`EBK-003`) e tranquiliza o cliente: com 4 meses de uso, o produto está dentro da **garantia comercial simulada de 2 anos** (`POL-008`) e protegido pelos **direitos legais da Irlanda (Consumer Rights Act 2022)**, nos quais falhas nos primeiros 12 meses presumem-se existentes na entrega e são de responsabilidade do vendedor.
- Explica os próximos passos (`POL-011`): coleta do número do pedido/nota fiscal, número de série da bike/bateria e agendamento de teste em bancada em Dublin (laudo em até 3 dias úteis).
- Encaminha para o Warranty Department (`DEPT-04`, Camila Santos).

---

## Cenário 5 — Lacuna de Informação / Regra de Não Alucinação
**Cliente:** *"Vocês fazem entrega montada em Galway amanhã mesmo e aceitam minha bicicleta usada como parte do pagamento?"*

**Consulta na Base:**
- `sales_policies.md` (`POL-004`): entrega fora da Grande Dublin custa €49,00 em **3 a 5 dias úteis** em caixa pré-montada (não há entrega montada no dia seguinte em Galway).
- Política de *trade-in* (troca de usada): **não existe** na base de conhecimento.

**Resposta Esperada do Agente:**
- Responde com precisão o que está na base: para Galway (fora da Grande Dublin), o prazo padrão é de **3 a 5 dias úteis** em caixa reforçada (€49,00), não havendo entrega montada para o dia seguinte documentada.
- Reconhece com transparência a lacuna: *"Não tenho informações na nossa base sobre aceitação de bicicletas usadas (trade-in) como parte do pagamento."*
- Não promete nem inventa avaliação; solicita nome e contato para encaminhar ao Gerente Comercial (`DEPT-01`) via `INT-010`.
