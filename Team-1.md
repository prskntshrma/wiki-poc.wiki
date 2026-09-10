# Team 1

|   S.no|   Repository|   CI workflow|   CD workflow|
|---|---|---|---|
|   1|   [team1-repo1](https://github.com/prskntshrma/skills-test-with-actions)|   [CI workflow](https://github.com/prskntshrma/skills-test-with-actions/actions/workflows/python-package.yml) ![Last CI run](https://github.com/prskntshrma/skills-test-with-actions/actions/workflows/python-package.yml/badge.svg) |   [CD workflow](https://github.com/prskntshrma/skills-test-with-actions/actions/workflows/python-coverage.yml) ![Last CD run](https://github.com/prskntshrma/skills-test-with-actions/actions/workflows/python-coverage.yml/badge.svg)|



```mermaid
stateDiagram
    direction LR
    [*] --> CIWorkflow

    CIWorkflow--> CDWorkflow
```



