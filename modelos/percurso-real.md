# Pedido de percurso real (pela tela)

Para o agente de telas, depois que as trilhas passam nos próprios testes.

---

Suba o sistema em modo real de desenvolvimento (`<comando>`; nada de dados simulados nas telas) e percorra **pela tela, como um cliente novo**, sem gravar nada direto no banco:

`<cadastro → confirmação → criar conta/empresa → configuração → primeira ação de valor → ... → última ação>`

E o percurso do administrador: `<entrar → listar → agir → sair>`.

Regras:
- A única coisa que pode ser semeada por fora é `<ex.: certificado de teste>`; diga como fez.
- Se um passo for impossível pela tela, NÃO contorne em silêncio: registre o atalho que usou.
- Capturas em 360 px e 1440 px, sem rolagem lateral, em `<pasta de capturas fora do projeto>`.
- Serviços externos (governo, pagamento, e-mail, IA) ficam simulados; diga quais.

Relate, em no máximo 14 linhas:
1. **FUNCIONOU:** os passos, em ordem.
2. **QUEBROU:** rota, o que foi enviado, a resposta.
3. **ATALHOS:** tudo que foi gravado ou semeado por fora das telas.
4. **PARA O SERVIDOR:** lista numerada do que falta (rota inexistente, campo que nenhuma tela pede, formato divergente), com o formato que a tela espera.
5. **NÃO TESTEI:** navegadores, celular real, serviços reais, estados que não consegui provocar.

O Maestro repassa o item 4 aos donos das pastas e pede o percurso de novo até a lista de atalhos ficar vazia.
