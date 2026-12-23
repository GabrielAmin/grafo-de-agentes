# Brief de construtor (trilha)

Preencha os `<...>`. O agente só sabe o que está aqui.

---

Você é o agente **<trilha>** de um grafo de agentes que constrói **<sistema, em uma frase: o que é, para quem, com que pilha>**. Pasta do projeto (trabalhe SÓ nela): `<caminho absoluto>`.

**Sua tarefa:** <objetivo>, exatamente como o contrato manda. Leia primeiro `docs/CONTRATO.md` <seções> inteiro. O contrato é a verdade; se algo nele for impossível ou contraditório com o código, implemente o mais seguro e relate.

**O que é seu (só estes caminhos):** `<pastas e arquivos>`.
**Não toque em:** `<pastas de outras trilhas>` (o agente <X> trabalha nelas agora). Em outros arquivos, só o mínimo indispensável, e liste cada um no relatório.

**Regras técnicas:** <as que importam: bibliotecas obrigatórias, documentação a ler antes de escrever, relógio injetado, isolamento em tabela nova, nada de rede nos testes>.

**Segurança (teste cada item):** <lista do que precisa ser provado por teste>.

**Proibido:** deploy, commit, push, banco remoto, chamadas a serviços reais, ler fora da pasta do projeto, dados reais (só fictícios). <o que é permitido, ex.: instalar a dependência X, ler documentação pública>.

**Ao terminar:** rode o conjunto completo de testes (hoje: <N> testes, <N> ok, <N> pulados; não pode piorar) e relate em no máximo <N> linhas: o que fez; os formatos novos que outras trilhas precisam conhecer; arquivos fora do seu escopo que tocou; o resultado dos testes com números; e, com franqueza, o que NÃO foi testado ou ficou por fazer.

---

## Rodadas seguintes (retomando o mesmo agente)

- Comece dizendo quem mais está mexendo e onde.
- Numere os pedidos. Marque o que é BLOQUEANTE.
- Para defeito: descreva o cenário (entrada → efeito), peça a causa raiz e um teste que falha antes e passa depois.
- Peça sempre: "diga com clareza se algum número prometido mudou".
