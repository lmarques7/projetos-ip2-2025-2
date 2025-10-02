# Sistema de Locação de Equipamentos e Reserva de Locais Esportivos

## Descrição

Este sistema tem como objetivo gerenciar a locação de equipamentos esportivos e a reserva de locais em um centro esportivo, clube ou academia. Ele permite o cadastro de clientes, equipamentos, locais (quadras, campos, salas, pistas), reservas e empréstimos, além do controle de devoluções, atrasos e manutenção de equipamentos.

Cada local possui informações como nome, tipo (quadra de futebol, quadra de tênis, sala de dança, pista de corrida etc.), capacidade e recursos disponíveis (iluminação, vestiário, placar eletrônico). Cada equipamento pode ser associado a um local específico ou estar disponível para uso geral.

Os clientes podem reservar locais para praticar esportes e, no mesmo processo, locar equipamentos necessários. O sistema deve garantir a disponibilidade tanto dos locais quanto dos equipamentos, evitando conflitos de agendamento.

Relatórios de utilização, histórico de reservas e locações, bem como estatísticas de uso de equipamentos e locais devem estar disponíveis, com exportação em PDF ou CSV.

## Requisitos Funcionais

### 1. Gerenciamento de Clientes

- **REQ01**: Permitir cadastro de clientes com nome, documento, telefone e e-mail.
- **REQ02**: Manter histórico de reservas de locais e locações de equipamentos realizadas por cada cliente.

### 2. Gerenciamento de Equipamentos

- **REQ03**: Permitir cadastro de equipamentos com nome, tipo, quantidade, valor de locação e condição atual.
- **REQ04**: Associar equipamentos a locais específicos (ex: raquetes a quadra de tênis, bolas ao campo de futebol).
- **REQ05**: Controlar status dos equipamentos (disponível, emprestado, reservado, em manutenção).

### 3. Gerenciamento de Locais

- **REQ06**: Permitir cadastro de locais esportivos com nome, tipo, capacidade, recursos disponíveis e valor de reserva.
- **REQ07**: Controlar status dos locais (disponível, reservado, em manutenção).

### 4. Reservas de Locais e Equipamentos

- **REQ08**: Permitir a reserva de locais para uma data e horário específicos, vinculando cliente e participantes.
- **REQ09**: Permitir que uma reserva de local inclua também os equipamentos necessários, respeitando disponibilidade.
- **REQ10**: Cancelar reservas apenas até um prazo limite antes do horário reservado.
- **REQ11**: Impedir que um local ou equipamento seja reservado para dois clientes no mesmo horário.

### 5. Empréstimos e Devoluções de Equipamentos

- **REQ12**: Permitir empréstimos de equipamentos vinculados a uma reserva de local ou a uma locação independente.
- **REQ13**: Registrar devoluções de equipamentos, atualizando o estoque.
- **REQ14**: Registrar atrasos na devolução, aplicando multa proporcional ao tempo excedido.
- **REQ15**: Permitir registrar danos e encaminhar equipamentos para manutenção, alterando o status.

### 6. Pagamentos

- **REQ16**: Permitir registro de pagamentos de reservas de locais e locações de equipamentos, incluindo valor total, data e método de pagamento.
- **REQ17**: Controlar status do pagamento como “pendente” ou “concluído”.
- **REQ18**: Permitir cobrança de multa em caso de cancelamento fora do prazo.

### 7. Relatórios e Estatísticas

- **REQ19**: Gerar relatório de uso de locais por período, com taxa de ocupação.
- **REQ20**: Gerar relatório de equipamentos mais utilizados em determinado período.
- **REQ21**: Gerar relatório de clientes mais ativos em reservas e locações.
- **REQ22**: Permitir exportação de relatórios em **PDF** e **CSV**, com filtros e agrupamentos.

### 8. Regras e Restrições

- **REQ23**: Não permitir a reserva de local acima da capacidade máxima cadastrada.
- **REQ24**: Não permitir reserva de equipamentos em quantidade superior ao estoque disponível.
- **REQ25**: Bloquear reservas e empréstimos para clientes com pendências de devolução ou pagamento.
- **REQ26**: Apenas funcionários autorizados podem registrar manutenção em equipamentos e locais.

## Possíveis APIs/Bibliotecas a Serem Usadas

- **JavaFX** – Interface gráfica para cadastro, reservas e relatórios.
- **JDBC / Hibernate** – Persistência de dados e controle de relacionamentos.
- **Java Time API** – Controle de datas e horários de reservas e devoluções.
- **iText / JasperReports** – Exportação de relatórios em PDF.
- **Apache POI** – Exportação de dados em CSV ou Excel.
- **JUnit / Mockito** – Testes de regras de negócio (reservas, locações e pagamentos).
