---
name: "grafo-de-agentes"
description: "Método de engenharia por grafo de agentes para construir um app ou sistema inteiro: um Maestro orquestra agentes especializados (Arquiteto, construtores por trilha, Verificador de conteúdo, Revisor independente) em cima de um contrato único, com dono por pasta, percurso real e revisão adversarial. Usar em /grafo-de-agentes, 'monta o grafo de agentes', 'constrói esse sistema com agentes', ou quando o pedido for um produto grande demais para um agente só. Não usar para uma correção pontual, uma tela só ou uma pergunta."
---

# Grafo de agentes

Método para construir um sistema grande com vários agentes especializados sem que eles se atropelem. Nasceu na construção de um produto real: de sistema de uma empresa só para produto de várias empresas, com motor de regras, pagamentos, telas e IA, em rodadas, com cerca de 600 testes.

A ideia central: **agentes não conversam entre si. Conversam com um contrato escrito e com o Maestro.** O contrato é a única fonte de verdade; cada agente é dono de pastas, não de assuntos; e nenhum relato de agente vale como prova.

## Quando usar

Use quando o trabalho tem pelo menos três partes que podem andar ao mesmo tempo e precisam se encaixar (servidor, telas, conteúdo, integrações). Para menos que isso, faça direto: o grafo custa tokens e tempo de coordenação.

## Os papéis

| Papel | Faz | Nunca faz |
|---|---|---|
| **Maestro** (a sessão principal) | Traduz o pedido do dono para o vocabulário de cada setor, decide, distribui, confere, relata | Código de trilha; repassar achado sem conferir |
| **Arquiteto** | Escreve e mantém `docs/CONTRATO.md` | Código |
| **Construtores** (um por trilha) | Implementam a sua trilha dentro das suas pastas, com testes | Tocar pasta de outro; mudar o contrato |
| **Verificador de conteúdo** | Regras de negócio, leis, números: confere na fonte oficial | Afirmar de memória |
| **Agente de telas** | Telas contra dados simulados, depois contra o servidor real | Tocar o servidor |
| **Revisor independente** | Tenta quebrar, com provas executáveis, fora do projeto | Editar o projeto; ter visto a construção |

Retome o mesmo agente para a mesma trilha (ele guarda o contexto). Crie agente novo só para trilha nova ou para revisão, que precisa de olhar sem vício.

## As fases

### 0. Cercar o terreno (antes de qualquer agente)

1. **Cópia isolada.** Trabalhe numa cópia ou ramo separado. O que está em produção não é tocado até o fim. Escreva isso em todo brief.
2. **Regras fixas do dono**, que valem para todos os agentes: o que nunca pode (deploy, commit, banco remoto, chamadas a serviços reais, dados reais, ler fora da pasta) e o que pode (ler documentação pública). Copie a lista em cada brief; agente não herda regra.
3. **Protótipo visual aprovado** antes das telas reais, se houver interface. O dono reage melhor a uma tela do que a uma descrição.
4. **Decisões do dono** em lista separada: o que trava e o que não trava. Só pare por decisão que trava; nas outras, escolha o mais seguro, registre e siga.

### 1. Contrato primeiro

O Arquiteto escreve `docs/CONTRATO.md` antes de qualquer código: rotas com formato de entrada e saída, tabelas, funções compartilhadas, permissões, variáveis de ambiente, **trilhas com dono por pasta**, critérios de aceite por trilha e os encaixes reservados para rodadas futuras (só a interface, ninguém implementa).

Modelo em `modelos/contrato.md`.

Regras do contrato:
- Decisão do Maestro entra numerada no pedido ao Arquiteto; ele devolve os conflitos com o que já existe. Os conflitos dele costumam ter razão.
- Mudou o formato no meio da obra? O construtor escolhe o mais seguro, relata, e o Arquiteto alinha o contrato ao código no fim da rodada, **contando rotas e tabelas dos dois lados**.
- O contrato termina com "Pendências conhecidas antes de vender", em quatro grupos: depende do dono, de conta ou serviço real, de especialista (contador, advogado), de código.

### 2. Construir em trilhas paralelas

Cada trilha é um agente com pastas próprias. Duas trilhas nunca escrevem no mesmo arquivo. Se uma precisa de algo da outra, pede ao Maestro, que repassa ao dono.

Ordem que funcionou: fundação (dados, isolamento, contas) → motor de regras → cofre, fila e operação → integrações → telas com dados simulados → ligação das telas ao servidor real → recursos avançados (IA) por último, sobre o que já está estável.

Brief de construtor: modelo em `modelos/brief-construtor.md`. Um brief bom tem: quem ele é no grafo, o objetivo, o que ler primeiro, **as pastas que são dele e as que são proibidas**, quem mais está trabalhando agora e onde, as regras fixas, o que entregar e o tamanho máximo do relatório.

### 3. Percurso real

Depois que cada trilha passa nos próprios testes, um agente percorre o sistema **pela tela, como um cliente**, do cadastro até a última ação. É aqui que aparecem os buracos entre trilhas: rota que a tela chama e não existe, campo que nenhuma tela pede, exigência impossível de cumprir.

Exija a lista de **atalhos**: tudo que o agente gravou direto no banco ou semeou por fora das telas. Cada atalho é um caminho que o cliente real não consegue fazer. Repita o percurso até a lista ficar vazia (ou só com o que é legítimo semear, como um certificado de teste).

### 4. Revisão independente

Um agente novo, que não viu a construção, instruído a **achar defeito, não a confirmar**. Só lê o projeto; escreve as provas em pasta fora dele e as executa. Modelo em `modelos/brief-revisor.md`.

Cada achado tem gravidade, arquivo e linha, cenário concreto e prova executada (ou "só por leitura"). O Maestro distribui os achados aos donos das pastas; críticos e altos fecham antes de seguir, baixos podem ficar listados.

### 5. Fechar a rodada

1. O Maestro roda o conjunto completo de testes **ele mesmo**, com tudo parado.
2. Arquiteto alinha o contrato ao código.
3. Documentos vão para onde o dono guarda (não ficam soltos na máquina).
4. Memória do projeto: estado, o que nunca foi testado, decisões abertas.
5. Relato final ao dono.

## Regras do Maestro

**Traduzir antes de repassar.** O dono fala do jeito dele. Converta para o vocabulário técnico do setor que vai receber (design, fiscal, segurança) e devolva ao dono, em uma linha simples, como você entendeu.

**Relato de agente não é prova.** Antes de dizer ao dono que algo está pronto, olhe: rode os testes, abra a captura de tela, leia o trecho. Dois agentes que se contradizem significam que você precisa conferir o arquivo, não escolher um.

**Divergência entre agentes é informação.** Quando o conteúdo e o motor discordaram de um número, o motor recalculou e um dos dois estava errado. Nunca faça a média.

**Número e lei só com fonte.** Regra de negócio, alíquota, prazo: conferidos no texto oficial, com endereço e data, ou marcados "não verificado". O que está "não verificado" não é afirmado em tela, em promessa comercial nem pela IA. Desconfie também do que você mesmo afirmou em rodadas anteriores.

**Seguir sem parar, mas parar no que é do dono.** Decisão técnica reversível: decida e registre. Promessa comercial, custo, risco jurídico, tocar a produção, gastar dinheiro: pergunte, com a sua recomendação.

**Um problema que toca a produção** achado na cópia é relatado na hora, com o tamanho real do risco, e só é corrigido com o sim do dono.

## Armadilhas que já custaram caro

- **Testes rodando ao mesmo tempo que outro agente edita** geram falhas falsas e horas de caça a "teste que oscila". Avise cada agente de quem mais está mexendo e onde; conjunto completo só com a obra parada.
- **Teste que depende do relógio.** Todo prazo passa por um relógio injetado. Rode o conjunto simulando madrugada, meio-dia, quase meia-noite, virada de mês e de ano, nos fusos de desenvolvimento e de hospedagem. "Aumentar o prazo do teste" não é correção.
- **Agente que causa o problema que investiga.** Peça sempre a causa raiz e a prova de que o defeito existia antes da mexida dele.
- **Arquivo estranho ou vazio** criado por engano por um agente: confira o estado do repositório ao fim de cada rodada.
- **Estimativa conservadora demais ou otimista demais** de conteúdo: mande recalcular por cenário, com o motor, e mostre o cenário ao lado do número.
- **Tela que diz "feito" contra o que o sistema vê.** Prova enviada pelo usuário não vence dado contrário do próprio sistema.
- **Ação proposta por IA.** Quem escreve o resumo do que será feito é o servidor, com o dado real; execução só por clique, de uso único, por quem pediu, com permissão e estado conferidos de novo na hora.
- **Ambiente de desenvolvimento que não sobe sozinho** esconde defeitos do percurso real. Faça subir com um comando, e recusar-se a abrir se detectar configuração de produção.

## Como relatar ao dono

Linguagem simples, sem jargão, o resultado primeiro. Sempre com três blocos, quando existirem: o que está pronto e conferido; **o que não foi testado**; o que depende dele. Números de teste exatos (quantos, quantos passam, quantos pulados e por quê). Nunca "pronto" para o que só rodou com dados simulados: diga com o que rodou.

## Modelos

- `modelos/contrato.md`: esqueleto do contrato.
- `modelos/brief-construtor.md`: brief de trilha.
- `modelos/brief-revisor.md`: brief do revisor independente.
- `modelos/percurso-real.md`: pedido de percurso pela tela.
