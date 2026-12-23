# CONTRATO — <nome do sistema>

> Única fonte de verdade entre os agentes. Quem implementa segue o contrato; se ele for impossível ou contraditório, implementa o mais seguro e relata. Só o Arquiteto edita este arquivo.

## 1. O que é e para quem
Posicionamento, promessa (com a condição ao lado de cada número) e o que fica fora desta rodada.

## 2. Regras fixas
O que nenhum agente pode fazer. O que nunca é tocado (produção). Dados só fictícios.

## 3. Arquitetura e funções compartilhadas
Pilha, como abrir contexto e transação, relógio injetado (`ctx.agora`) como regra para todo prazo, erros padronizados, isolamento entre clientes.

## 4. Dados
Tabelas (SQL), quem é dono de cada faixa de migração, regra de isolamento obrigatória em tabela nova.

## 5. Regras de negócio
Formato dos arquivos de regra, o que é calculado por função pura, exemplos só de formato.

## 6. Rotas
| Método e caminho | Permissão | Entrada → saída | Dono |
|---|---|---|---|

## 7. Telas
Mapa de telas, estados obrigatórios (carregando, vazio, erro, sem permissão), componentes compartilhados, formatos de bloco e de cartão.

## 8. Trilhas e donos
| Trilha | Agente | Pastas que são dele | Depende de |
|---|---|---|---|

## 9. Critérios de aceite por trilha
O que precisa ser verdade, e testado, para a trilha ser aceita.

## 10. Encaixes da próxima rodada
Só interfaces reservadas (nomes de função, rotas, faixas de migração). Ninguém implementa agora.

## 11. Riscos e decisões do dono
Numeradas, cada uma com a recomendação.

## 12. Divergências entre contrato e código
Preenchido a cada alinhamento. Contagem de rotas e tabelas dos dois lados.

## 13. Pendências conhecidas antes de vender
- Depende do dono
- Depende de conta ou serviço real
- Depende de especialista (contador, advogado)
- Depende de código
- Nunca testado (com o quê rodou e com o quê não rodou)
