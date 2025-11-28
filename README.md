# 🔧 GitHub Standards Reusables

Repositório centralizado de workflows reutilizáveis, templates e padrões para GitHub Actions.

## 📁 Estrutura do Repositório

```
github-standards-reusables/
├── .github/
│   └── workflows/
│       ├── dotnet-tests.yml       # CI para projetos .NET
│       ├── security-codeql.yml    # Análise de segurança com CodeQL
│       ├── pr-labeler.yml         # Aplicação automática de labels em PRs
│       └── reusable-lint.yml      # Linting genérico para múltiplas linguagens
├── templates/
│   ├── pull_request_template.md   # Template padrão para Pull Requests
│   ├── issue_template.md          # Template padrão para Issues
│   └── bug_report.md              # Template específico para bugs
├── rulesets/
│   └── general-rules.json         # Regras gerais do repositório
└── CODEOWNERS                     # Definição de responsáveis por código

```

## 🚀 Workflows Reutilizáveis

### 1. dotnet-tests.yml
Executa testes em projetos .NET com configuração flexível.

**Uso:**
```yaml
jobs:
  test:
    uses: empreendimentopaguemenossa/github-standards-reusables/.github/workflows/dotnet-tests.yml@main
    with:
      dotnet-version: '9.0.x'
      configuration: 'Release'
```

**Inputs:**
- `dotnet-version` (opcional): Versão do .NET SDK (padrão: '9.0.x')
- `configuration` (opcional): Configuração de build (padrão: 'Release')

### 2. security-codeql.yml
Análise de segurança usando CodeQL para múltiplas linguagens.

**Uso:**
```yaml
jobs:
  security:
    uses: empreendimentopaguemenossa/github-standards-reusables/.github/workflows/security-codeql.yml@main
    with:
      languages: '["csharp", "javascript"]'
      queries: 'security-extended'
```

**Inputs:**
- `languages` (opcional): Array JSON de linguagens (padrão: '["csharp", "javascript"]')
- `queries` (opcional): Suite de queries CodeQL (padrão: 'security-extended')

### 3. pr-labeler.yml
Aplica labels automaticamente em Pull Requests baseado em arquivos alterados.

**Uso:**
```yaml
jobs:
  label:
    uses: empreendimentopaguemenossa/github-standards-reusables/.github/workflows/pr-labeler.yml@main
    with:
      config-path: '.github/labeler.yml'
```

**Inputs:**
- `config-path` (opcional): Caminho para arquivo de configuração (padrão: '.github/labeler.yml')

### 4. reusable-lint.yml
Linting genérico usando Super-Linter para múltiplas linguagens.

**Uso:**
```yaml
jobs:
  lint:
    uses: empreendimentopaguemenossa/github-standards-reusables/.github/workflows/reusable-lint.yml@main
    with:
      validate-all-codebase: false
      default-branch: 'main'
```

**Inputs:**
- `validate-all-codebase` (opcional): Validar todo o código ou apenas alterações (padrão: false)
- `default-branch` (opcional): Nome da branch principal (padrão: 'main')

## 📋 Templates

### Pull Request Template
Template completo para PRs incluindo:
- Descrição de mudanças
- Tipo de mudança
- Checklist de qualidade
- Links para issues relacionadas

### Issue Template
Template genérico para issues com:
- Descrição do problema
- Comportamento esperado vs atual
- Informações de ambiente
- Passos para reproduzir

### Bug Report
Template específico para reports de bugs com:
- Descrição detalhada do bug
- Passos de reprodução
- Screenshots e logs
- Checklist de validação

## 🔒 Configuração de Acesso

Para usar estes workflows reutilizáveis em repositórios **Internal** do GitHub Enterprise:

1. Vá em **Settings** → **Actions** → **General** neste repositório
2. Em **"Access"**, selecione: **"Accessible from repositories in the 'empreendimentopaguemenossa' organization"**

## 📝 CODEOWNERS

O arquivo CODEOWNERS define responsáveis por revisar mudanças em diferentes partes do repositório:
- `.github/workflows/` → @team-ci
- `templates/` → @team-docs
- Arquivos gerais → @team-admin

## 🤝 Como Contribuir

1. Crie uma branch para sua feature/fix
2. Faça suas alterações seguindo os padrões
3. Abra um Pull Request usando o template
4. Aguarde revisão dos CODEOWNERS

## 📚 Documentação Adicional

- [GitHub Actions - Reusable Workflows](https://docs.github.com/en/actions/using-workflows/reusing-workflows)
- [CodeQL Documentation](https://codeql.github.com/docs/)
- [Super-Linter](https://github.com/super-linter/super-linter)