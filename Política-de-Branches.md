## Política de Branches

Deverão ser geradas versões para cada grupo de operações de refatoração realizadas, dessa forma, serão criadas branches para cada grupo de operações, a partir da branch **devel**. Quando o grupo de operações terminar de ser aplicado, a branch deverá ser mesclada com a **devel** e se tudo está correto, uma **release** deverá ser gerada com a tag da versão. A branch master do fork deverá se manter alinhada com a branch master do upstream, mantendo o código atualizado.

## Padrão de commit

Cada commit deverá informar qual suíte de teste é referente, isto é, RDGNode ou FDTMCToParamTest, e qual a técnica aplicada, por exemplo:

    RDGNode: removing assignments to parameters

Além disso, deve conter em sua mensagem um breve relato das alterações realizadas com as seguintes informações:

- “mau-cheiro” de código identificado
- operação de refatoração aplicada
- classe / atributo / método impactado
- resultado da refatoração no projeto da aplicação
    - classe nova criada / extinta?
    - atributo / método movido?
    - associações entre classes foram criadas ou extintas?
