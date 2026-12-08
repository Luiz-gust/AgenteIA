# Módulo E — Políticas de Aluguel de Bicicletas (Simulado)

> **Nota:** Regras hipotéticas da E-Bike House para demonstração operacional na Irlanda.

## 1. Requisitos e Documentação (`POL-005`)
- **Idade Mínima:** **18 anos** completos (menores de 18 anos só podem andar como passageiros em cargo bikes compatíveis com cadeirinha homologada, acompanhados por responsável).
- **Documentação Obrigatória:**
  1. Documento oficial com foto válido (Passaporte, Cartão de Residência IRP ou Carteira de Motorista irlandesa/UE).
  2. Cartão de crédito ou débito nominal para pré-autorização da caução (*security deposit*).
  3. Comprovante de endereço na Irlanda (ou reserva de hotel/hospedagem em Dublin para turistas).

## 2. Caução, Retirada e Devolução (`POL-006`)
- **Caução (*Security Deposit*):** Varia de **€200 a €450** conforme o modelo (`rental_pricing.csv`), bloqueada via pré-autorização no cartão no momento da retirada e estornada integralmente em até **3 dias úteis** após a devolução sem avarias.
- **Horário de Retirada e Devolução:** Unidade Dublin 2 (`Grand Canal Dock`), dentro do horário comercial (Seg–Sex 09:00–18:30, Sáb 09:30–17:00).
- **Aluguel por Dia:** Válido por **24 horas** (ou devolução até as 18:00 do mesmo dia para diária de passeio, conforme contrato escolhido).
- **Bônus Test-to-Buy:** Se o cliente alugar uma e-bike por até 1 semana e decidir comprar um modelo novo na loja em até 15 dias, **100% do valor do aluguel (até o limite de 1 semana)** é abatido do preço da compra.

## 3. Atrasos, Cancelamentos e Danos (`POL-007`)
- **Tolerância de Atraso:** **15 minutos** de tolerância gratuita.
- **Multa por Atraso:** Após 15 minutos, cobra-se a tarifa horária do modelo (`Hourly_Rate_EUR`) por hora adicional; atrasos acima de 3 horas sem aviso prévio convertem-se em cobrança de **1 diária adicional** (`Daily_Rate_EUR`).
- **Política de Cancelamento:**
  - Cancelamento com **24 horas ou mais** de antecedência: reembolso de **100%**.
  - Cancelamento entre **24h e 6h** antes da retirada: reembolso de **50%** ou remarcação gratuita.
  - Menos de **6 horas** ou *no-show*: sem reembolso do primeiro dia/reserva.
- **Responsabilidade por Danos, Furto e Uso:**
  - O locatário é responsável por prender a bicicleta em ponto fixo usando o cadeado fornecido sempre que deixá-la sem vigilância.
  - Desgaste normal de uso está incluído. Danos por queda, mau uso ou perda de acessórios/chaves são descontados da caução conforme tabela da oficina (`maintenance_services.csv`).
  - Em caso de furto com cadeado rompido e boletim de ocorrência (*Garda report*) apresentado, aplica-se franquia máxima equivalente ao valor da caução (desde que o cadeado tenha sido utilizado corretamente); sem uso do cadeado, o locatário responde pelo valor residual do bem.
  - É proibido sublocar, remover a bateria para uso em outra bike ou ultrapassar a área da República da Irlanda sem autorização prévia de `DEPT-02`.
