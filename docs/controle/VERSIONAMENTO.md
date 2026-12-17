> **Documento histórico da modelagem de 11/11/2026.** Consulte `docs/PLANO_TESTES.md` e o README da main para testes executados e requisitos vigentes. Este documento não é comprovação de execução.

# Controle de versões — Dio.Bootcamp.BancoPan.DesafioPooDio

**v1.0.0 · 11/11/2026 · base `d6d2eb109f69386e01644ab1922ae0866772a18e` · análise do código, sem execução de testes neste PR.**

| ID | Documento | Versão |
|---|---|---|
| Dio.Bootcamp.BancoPan.DesafioPooDio-PRJ | [Especificação](../projeto/ESPECIFICACAO.md) | 1.0.0 |
| Dio.Bootcamp.BancoPan.DesafioPooDio-UML | [Modelo e sequência](../uml/README.md) | 1.0.0 |
| Dio.Bootcamp.BancoPan.DesafioPooDio-TST | [Plano de testes](../testes/PLANO_DE_TESTES.md) | 1.0.0 |

MAJOR: quebra de contrato/regra; MINOR: caso de uso ou cobertura nova; PATCH: documentação. Para cada alteração, relacionar ID do teste, diagrama e commit e atualizar o histórico antes do merge.

## Reconciliação de documentação — 14/11/2026

Especificação, matriz de casos e UML preservados da branch original de 11/11, sem alterar o código e os testes já integrados à `main`. Os documentos históricos não são evidência atual de testes; consultar o plano vigente e GitHub Actions.

## 1.0.1 documental — compilação a partir das fontes (26/11/2026)

Seis arquivos `.class` gerados foram retirados do Git. O README e o [plano de testes vigente](../PLANO_TESTES.md) descrevem a compilação e a verificação do rastreamento. No commit `e0239c7a8a642441aa94dec2ad834a95cd0cf0f3`, a compilação em pasta vazia com JDK 17, a execução de `Main`, os testes de domínio e a lista vazia de `.class` rastreados foram verificados.

## 1.1.0 documental — inscrição com conteúdo inválido (14/12/2026)

`Dev.inscreverBootcamp` verifica todos os conteúdos antes de alterar a fila. O teste T05 do [plano vigente](../PLANO_TESTES.md) cobre o caso em que um item nulo vem depois de um curso válido e verifica a fila, o cadastro de alunos e o XP. O [diagrama de sequência](../uml/02_sequencia.puml) continua representando o caminho de uma inscrição válida.

## Runtime das ações do CI · 17/12/2026

Checkout 7.0.1 e setup-java 6.3.0 executam em Node.js 24. O workflow usa Temurin 17 para compilar as fontes e rodar a suíte de domínio, com anotações do compilador habilitadas.
