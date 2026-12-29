# Telemetria Modbus multimarcas — drivers customizados

## Contexto
Medidores de energia e utilidades de vários fabricantes, sem integração nativa
com a plataforma de monitoramento. Sem telemetria, não havia como enxergar
consumo por unidade nem sustentar ações de eficiência.

## O que foi construído
- Drivers próprios em **Modbus RS485/TCP** para equipamentos multimarcas,
  mapeando registradores a partir dos manuais e validando em campo.
- Integração via gateways de coleta para a plataforma de dashboards,
  totalizando cerca de 85 pontos/séries de medição.
- Reconciliação entre inventário de pontos físicos e séries no sistema,
  com pendências rastreadas ponto a ponto.

## Resultado associado
Base de dados que sustentou, em 2022–2023, redução média de 15% no consumo
de energia (picos de 40% em instalações específicas).

## Stack
Modbus RTU/TCP · gateways de telemetria · dashboards de energia · Python

*Exemplo anonimizado; mapas de registradores de demonstração são fictícios.*
