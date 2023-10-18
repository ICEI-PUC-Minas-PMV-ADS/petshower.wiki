# Padrões de Versionamento de Código Pet Shower

Nossa equipe adota uma abordagem estruturada e organizada para o versionamento de código, a fim de facilitar a colaboração eficaz, o gerenciamento de lançamentos e a clareza nas mudanças realizadas. Dois dos principais padrões que utilizamos são o Gitflow e os Commits Semânticos.

## Gitflow

O Gitflow é um modelo de fluxo de trabalho Git que define regras claras para a organização do desenvolvimento e lançamento de software. Aqui estão os principais conceitos do Gitflow que seguimos:

- **Branches principais:**
  - `master`: Reflete a versão de produção do software.
  - `develop`: É a base para desenvolvimento contínuo.
- **Branches de recursos:**
  - `feature/*`: Criados para desenvolver novos recursos.
  - `hotfix/*`: Criados para resolver problemas de produção.
- **Branches de lançamento:**  
  - `release/*`: Preparam o software para um lançamento.
- **Branches de suporte:**  
  - `support/*`: Usados para manter versões legadas.

O Gitflow nos ajuda a manter um fluxo de trabalho organizado, garantindo que as novas funcionalidades sejam desenvolvidas e testadas sem afetar a versão de produção.

## Commits Semânticos

Os commits semânticos são uma prática que adotamos para tornar as mensagens de commit mais descritivas e significativas. Seguimos o padrão Conventional Commits, que consiste em uma estrutura específica para as mensagens de commit:

- `feat`: Para adicionar novas funcionalidades.
- `fix`: Para correção de bugs.
- `docs`: Para atualização de documentação.
- `chore`: Para tarefas de manutenção, como atualizações de dependências.
- `style`: Para melhorias de formatação e estilo de código.
- `refactor`: Para refatorações de código.
- `test`: Para adicionar ou modificar testes.

Além disso, usamos prefixos opcionais, como `BREAKING CHANGE`, para destacar alterações que quebram a compatibilidade.

### Exemplo de Commit Semântico:

```plaintext
feat: Adicione a funcionalidade de login com autenticação de dois fatores

BREAKING CHANGE: Esta alteração exige uma atualização na configuração do aplicativo.
```

Os Commits Semânticos tornam mais fácil entender o propósito de cada commit e ajudam na geração automática de notas de lançamento.

Ao seguir esses padrões, nossa equipe mantém um histórico de versões claro e gerenciável, permitindo a rastreabilidade das alterações e a comunicação eficaz entre os membros da equipe. Esses padrões também facilitam a geração de changelogs e a automação de processos de implantação.

Lembre-se de sempre seguir esses padrões de versionamento de código em nosso repositório para garantir a consistência e a qualidade do nosso software.