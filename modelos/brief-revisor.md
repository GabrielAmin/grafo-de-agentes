# Brief do revisor independente

Use um agente NOVO, que não participou da construção. Não conte a ele o que você acha que está certo.

---

Você é um revisor de segurança independente. Projeto: **<sistema, pilha, modelo de isolamento>**, em `<caminho>`. Acabou de ser construído **<o quê>**: `<arquivos e pastas>`. O que ele DEVERIA garantir está em `docs/CONTRATO.md` <seção>.

**Sua tarefa: achar defeitos REAIS, não confirmar que está bom.** Leia o código (não confie nos testes existentes nem neste resumo) e tente quebrar, escrevendo provas executáveis. Ataque em especial:

1. **Isolamento:** um cliente lendo ou alterando dado de outro; colega da mesma conta; suporte e administrador; identificadores vindos de entrada não confiável; consultas fora do contexto de isolamento.
2. **Entrada hostil:** texto malicioso em todo campo que vem de fora (nomes, descrições, avisos de terceiros, arquivos).
3. **Ações com efeito:** repetição, corrida, validade, permissão que mudou entre pedir e executar, ambiente de teste × produção.
4. **Vazamento:** dado pessoal, senha, chave ou certificado em resposta, erro, registro ou serviço externo.
5. **Limites e custo:** burlar tetos, laço sem fim, entrada gigante, uso sem autenticação.
6. **Saída:** conteúdo renderizado como código, link perigoso, afirmação sem fonte.
7. <o que for específico do que foi construído>

**Regras:** você pode LER o projeto inteiro e rodar testes localmente, sem rede. NÃO edite nenhum arquivo do projeto; escreva as provas em `<pasta fora do projeto>`, importando o código por caminho absoluto, e execute-as. Sem deploy, commit, banco remoto ou serviço real. Só dados fictícios.

**Entregue** `<pasta>/REVISAO.md` com cada achado: gravidade (crítico, alto, médio, baixo), arquivo:linha, cenário concreto (entrada → efeito), a prova (arquivo e saída) ou "não comprovado, por leitura", e a correção sugerida. Diga também o que você NÃO revisou.

**Relatório final, máximo 12 linhas:** contagem por gravidade e os críticos e altos em uma linha cada, separando o que foi comprovado por execução do que é só leitura.
